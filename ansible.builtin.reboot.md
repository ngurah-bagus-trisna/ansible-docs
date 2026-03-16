> MODULE [1mansible.builtin.reboot[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/reboot.py)

  Reboot a machine, wait for it to go down, come back up, and respond
  to commands.
  For Windows targets, use the ansible.windows.win_reboot module
  instead.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   boot_time_command  Command to run that returns a unique string
                      indicating the last time the system was booted.
                      Setting this to a command that has different
                      output each time it is run will cause the task
                      to fail.
        default: cat /proc/sys/kernel/random/boot_id
        type: str

   connect_timeout  Maximum seconds to wait for a successful
                    connection to the managed hosts before trying
                    again.
                    If unspecified, the default setting for the
                    underlying connection plugin is used.
        default: null
        type: int

   msg     Message to display to users before reboot.
        default: Reboot initiated by Ansible
        type: str

   post_reboot_delay  Seconds to wait after the reboot command was
                      successful before attempting to validate the
                      system rebooted successfully.
                      This is useful if you want wait for something to
                      settle despite your connection already working.
        default: 0
        type: int

   pre_reboot_delay  Seconds to wait before reboot. Passed as a
                     parameter to the reboot command.
                     On Linux, macOS and OpenBSD, this is converted to
                     minutes and rounded down. If less than 60, it
                     will be set to 0.
                     On Solaris and FreeBSD, this will be seconds.
        default: 0
        type: int

   reboot_command  Command to run that reboots the system, including
                   any parameters passed to the command.
                   Can be an absolute path to the command or just the
                   command name. If an absolute path to the command is
                   not given, `search_paths' on the target system will
                   be searched to find the absolute path.
                   This will cause `pre_reboot_delay',
                   `post_reboot_delay', and `msg' to be ignored.
        default: '[determined based on target OS]'
        type: str

   reboot_timeout  Maximum seconds to wait for machine to reboot and
                   respond to a test command.
                   This timeout is evaluated separately for both
                   reboot verification and test command success so the
                   maximum execution time for the module is twice this
                   amount.
        default: 600
        type: int

   search_paths  Paths to search on the remote machine for the
                 `shutdown' command.
                 [4mOnly[0m these paths will be searched for the
                 `shutdown' command. `PATH' is ignored in the remote
                 node when searching for the `shutdown' command.
        default: [/sbin, /bin, /usr/sbin, /usr/bin, /usr/local/sbin]
        elements: str
        type: list

   test_command  Command to run on the rebooted host and expect
                 success from to determine the machine is ready for
                 further tasks.
        default: whoami
        type: str

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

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
      * `PATH' is ignored on the remote node when searching for
        the `shutdown' command. Use `search_paths' to specify
        locations to search if the default paths do not work.

[1mSEE ALSO:[0m
      * Module ansible.windows.win_reboot

[1mAUTHOR[0m: Matt Davis (@nitzmahone), Sam Doran (@samdoran)

[1mEXAMPLES:[0m
- name: Unconditionally reboot the machine with all defaults
  ansible.builtin.reboot:

- name: Reboot a slow machine that might have lots of updates to apply
  ansible.builtin.reboot:
    reboot_timeout: 3600

- name: Reboot a machine with shutdown command in unusual place
  ansible.builtin.reboot:
    search_paths:
     - '/lib/molly-guard'

- name: Reboot machine using a custom reboot command
  ansible.builtin.reboot:
    reboot_command: launchctl reboot userspace
    boot_time_command: uptime | cut -d ' ' -f 5

- name: Reboot machine and send a message
  ansible.builtin.reboot:
    msg: "Rebooting machine in 5 seconds"

[1mRETURN VALUES:[0m

   elapsed  The number of seconds that elapsed waiting for the system
            to be rebooted.
        returned: always
        sample: 23
        type: int

   rebooted  true if the machine was rebooted
        returned: always
        sample: true
        type: bool

