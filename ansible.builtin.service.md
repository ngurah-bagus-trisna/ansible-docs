> MODULE [1mansible.builtin.service[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/service.py)

  Controls services on remote hosts. Supported init systems include
  BSD init, OpenRC, SysV, Solaris SMF, systemd, upstart.
  This module acts as a proxy to the underlying service manager
  module. While all arguments will be passed to the underlying module,
  not all modules support the same arguments. This documentation only
  covers the minimum intersection of module arguments that all service
  manager modules support.
  This module is a proxy for multiple more specific service manager
  modules (such as ansible.builtin.systemd and
  ansible.builtin.sysvinit). This allows management of a heterogeneous
  environment of machines without creating a specific task for each
  service manager. The module to be executed is determined by the
  `use' option, which defaults to the service manager discovered by
  ansible.builtin.setup.  If ansible.builtin.setup was not yet run,
  this module may run it.
  For Windows targets, use the ansible.windows.win_service module
  instead.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   arguments  Additional arguments provided on the command line.
              While using remote hosts with systemd this setting will
              be ignored.
        aliases: [args]
        default: ''
        type: str

   enabled  Whether the service should start on boot.
            At least one of `state' and `enabled' are required.
        default: null
        type: bool

   [1mname[0m    Name of the service.
        type: str

   pattern  If the service does not respond to the status command,
            name a substring to look for as would be found in the
            output of the `ps' command as a stand-in for a status
            result.
            If the string is found, the service will be assumed to be
            started.
            While using remote hosts with systemd this setting will be
            ignored.
        default: null
        type: str

   runlevel  For OpenRC init scripts (e.g. Gentoo) only.
             The runlevel that this service belongs to.
             While using remote hosts with systemd this setting will
             be ignored.
        default: default
        type: str

   sleep   If the service is being `restarted' then sleep this many
           seconds between the stop and start command.
           This helps to work around badly-behaving init scripts that
           exit immediately after signaling a process to stop.
           Not all service managers support sleep, i.e when using
           systemd this setting will be ignored.
        default: null
        type: int

   state   `started'/`stopped' are idempotent actions that will not
           run commands unless necessary.
           `restarted' will always bounce the service.
           `reloaded' will always reload.
           At least one of `state' and `enabled' are required.
           Note that `reloaded' will start the service if it is not
           already started, even if your chosen init system wouldn't
           normally.
        choices: [reloaded, restarted, started, stopped]
        default: null
        type: str

   use     The service module actually uses system specific modules,
           normally through auto detection, this setting can force a
           specific module.
           Normally it uses the value of the `ansible_service_mgr'
           fact and falls back to the `ansible.legacy.service' module
           when none matching is found.
           The 'old service module' still uses autodetection and in no
           way does it correspond to the `service' command.
        default: auto
        type: str

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: full

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: support depends on the underlying plugin invoked
        support: N/A

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        details: support depends on the underlying plugin invoked
        support: N/A

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        details: The support depends on the availability for the specific plugin for each
          platform and if fact gathering is able to detect it
        platforms: all
        support: N/A

[1mNOTES:[0m
      * For AIX, group subsystem names can be used.
      * The `service' command line utility is not part of any
        service manager system but a convenience. It does not
        have a standard implementation across systems, and this
        action cannot use it directly. Though it might be used
        if found in certain circumstances, the detected system
        service manager is normally preferred.

[1mSEE ALSO:[0m
      * Module ansible.windows.win_service

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Start service httpd, if not started
  ansible.builtin.service:
    name: httpd
    state: started

- name: Stop service httpd, if started
  ansible.builtin.service:
    name: httpd
    state: stopped

- name: Restart service httpd, in all cases
  ansible.builtin.service:
    name: httpd
    state: restarted

- name: Reload service httpd, in all cases
  ansible.builtin.service:
    name: httpd
    state: reloaded

- name: Enable service httpd, and not touch the state
  ansible.builtin.service:
    name: httpd
    enabled: yes

- name: Start service foo, based on running process /usr/bin/foo
  ansible.builtin.service:
    name: foo
    pattern: /usr/bin/foo
    state: started

- name: Restart network service for interface eth0
  ansible.builtin.service:
    name: network
    state: restarted
    args: eth0

