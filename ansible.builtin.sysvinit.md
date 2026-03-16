> MODULE [1mansible.builtin.sysvinit[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/sysvinit.py)

  Controls services on target hosts that use the SysV init system.

[1mOPTIONS[0m (red indicates it is required):

   arguments  Additional arguments provided on the command line that
              some init scripts accept.
        aliases: [args]
        default: null
        type: str

   daemonize  Have the module daemonize as the service itself might
              not do so properly.
              This is useful with badly written init scripts or
              daemons, which commonly manifests as the task hanging as
              it is still holding the tty or the service dying when
              the task is over as the connection closes the session.
        default: false
        type: bool

   enabled  Whether the service should start on boot. At least one of
            `state' and `enabled' are required.
        default: null
        type: bool

   [1mname[0m    Name of the service.
        aliases: [service]
        type: str

   pattern  A substring to look for as would be found in the output of
            the [4mps[0m command as a stand-in for a status result.
            If the string is found, the service will be assumed to be
            running.
            This option is mainly for use with init scripts that don't
            support the `status' option.
        default: null
        type: str

   runlevels  The runlevels this script should be enabled/disabled
              from.
              Use this to override the defaults set by the package or
              init script itself.
        default: null
        elements: str
        type: list

   sleep   If the service is being `restarted' or `reloaded' then
           sleep this many seconds between the stop and start command.
           This helps to workaround badly behaving services.
        default: 1
        type: int

   state   `started'/`stopped' are idempotent actions that will not
           run commands unless necessary. Not all init scripts support
           `restarted' nor `reloaded' natively, so these will both
           trigger a stop and start as needed.
        choices: [started, stopped, restarted, reloaded]
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * One option other than name is required.
      * The service names might vary by specific
        OS/distribution.

[1mREQUIREMENTS:[0m  That the service managed has a corresponding init
        script.


[1mAUTHOR[0m: Ansible Core Team

[1mEXAMPLES:[0m
- name: Make sure apache2 is started
  ansible.builtin.sysvinit:
      name: apache2
      state: started
      enabled: yes

- name: Sleep for 5 seconds between stop and start command of badly behaving service
  ansible.builtin.sysvinit:
      name: apache2
      state: restarted
      sleep: 5

- name: Make sure apache2 is started on runlevels 3 and 5
  ansible.builtin.sysvinit:
      name: apache2
      state: started
      enabled: yes
      runlevels:
        - 3
        - 5

[1mRETURN VALUES:[0m

   results  results from actions taken
        returned: always
        type: complex
        contains:

           name  Name of the service
          returned: always
          sample: apache2
          type: str

           status  Status of the service
          returned: changed
          sample:
            enabled:
              changed: true
              rc: 0
              stderr: ''
              stdout: ''
            stopped:
              changed: true
              rc: 0
              stderr: ''
              stdout: 'Stopping web server: apache2.
          
                '
          type: dict

