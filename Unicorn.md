```ruby
include_recipe 'resource-control'
include_recipe 'smf'

current_path = '/opt/my-app/app/current'
rails_env = node.chef_environment
user = 'my-user'
project = 'my-app'
unicorn_ctl = '/opt/local/share/smf/unicorn_ctl'
unicorn_conf = "#{current_path}/config/unicorn/#{rails_env}"
ruby_path = '/path/to/ruby/bin'
garbage_collection_env = {
  'RUBY_GC_HEAP_INIT_SLOTS' => 500000,
  'RUBY_HEAP_SLOTS_INCREMENT' => 250000,
  'RUBY_HEAP_SLOTS_GROWTH_FACTOR' => 1,
  'RUBY_GC_MALLOC_LIMIT' => 50000000,
  'RUBY_GC_HEAP_INIT_SLOTS' => 500000
}

resource_control_project project do
  comment 'unicorns for my-app'
  users user
end

template unicorn_ctl do
  source 'unicorn_ctl.erb'
  mode 0755
end

smf 'unicorn' do
  user user
  project project
  start_command unicorn_ctl
  stop_command unicorn_ctl
  refresh_command unicorn_ctl
  refresh_timeout 45
  start_timeout 90
  stop_timeout 30
  ignore ['core','signal']
  working_directory current_path

  property_groups({
    'config' => {
      'unicorn_conf' => unicorn_conf,
      'rails_env' => rails_env
    }
  })

  environment({
    'LANG' => "en_us.UTF-8",
    'LC_LANG' => 'en_us.UTF-8',
    'RAILS_ENV' => rails_env,
    'BUNDLE_GEMFILE' => "#{current_path}/Gemfile",
    'PATH' => "#{ruby_path}:/opt/local/gnu/bin:/opt/local/bin:/usr/bin:/usr/sbin:/usr/local/sbin:/usr/local/bin:/sbin:/bin",
  }.merge(garbage_collection_env))
end
```

Where `unicorn_ctl` is:

```bash
#!/bin/bash

# This script is designed to work with SMF to control Unicorn processes.
# SMF will pass $SMF_METHOD with the exec/command that it passes, so
# if you type `svcadm refresh`, $SMF_METHOD will be set to `refresh`.
#
# stop    - write a maintenance file, sleep, then gracefully quit. Unicorn
#           should be configured to respond with 404 to the status page, and
#           HAProxy to stop queueing to the server on 404 status.
# start   - clear maintenance file and start.
# refresh - 0-downtime restart of Unicorn.

. /lib/svc/share/smf_include.sh

MAINT_FILE=/tmp/unicorn-maintenance

result=${SMF_EXIT_OK}

if [ -z "$SMF_FMRI" ]; then
  SMF_FMRI="svc:/application/management/unicorn:default"
fi

case "$SMF_METHOD" in
'start')
  rm -f ${MAINT_FILE}

  unicorn_conf=`svcprop -p config/unicorn_conf $SMF_FMRI`
  rails_env=`svcprop -p config/rails_env $SMF_FMRI`

  bundle exec unicorn_rails -c ${unicorn_conf} -E ${rails_env} -D
  ;;
'stop')
  touch ${MAINT_FILE}
  sleep 5
  contract=`svcprop -p restarter/contract $SMF_FMRI`
  smf_kill_contract ${contract} WINCH
  smf_kill_contract ${contract} QUIT
  ;;
'refresh')
  # EXPERIMENTAL
  home_dir=`svcprop -p method_context/working_directory $SMF_FMRI`
  master_pid=`cat "$home_dir/tmp/pids/unicorn.pid"`

  # command the master unicorn to spawn a new offspring
  kill -s USR2 $master_pid

  # wait for new unicorns to finish booting up, then close down the original master pid.
  sleep 15

  # tell old master unicorn to stop receiving requests
  kill -s WINCH $master_pid
  kill -s QUIT $master_pid
  ;;
*)
  echo "Usage: $0 [start|stop|refresh]" >&2
  exit 1
  ;;
esac

exit ${result}
```

Note that before stopping, this script touches a file in /tmp. We pair this with our health check status rack middleware, which returns a 404 if this file exists. HAProxy can be configured to stop routing traffic to a server if its status page returns 404 (http://cbonte.github.io/haproxy-dconv/configuration-1.5.html#4-http-check%20disable-on-404).

Also note that the no downtime `refresh` is experimental.