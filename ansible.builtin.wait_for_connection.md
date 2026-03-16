> MODULE [1mansible.builtin.wait_for_connection[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/wait_for_connection.py)

  Waits for a total of `timeout' seconds.
  Retries the transport connection after a timeout of
  `connect_timeout'.
  Tests the transport connection every `sleep' seconds.
  This module makes use of internal ansible transport (and
  configuration) and the ansible.builtin.ping/ansible.windows.win_ping
  modules to guarantee correct end-to-end functioning.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   connect_timeout  Maximum number of seconds to wait for a connection
                    to happen before closing and retrying.
        default: 5
        type: int

   delay   Number of seconds to wait before starting to poll.
        default: 0
        type: int

   sleep   Number of seconds to sleep between checks.
        default: 1
        type: int

   timeout  Maximum number of seconds to wait for.
        default: 600
        type: int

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
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        details: As long as there is a connection plugin
        platforms: all
        support: N/A

[1mSEE ALSO:[0m
      * Module ansible.builtin.wait_for
           The official documentation on the
           ansible.builtin.wait_for module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/wait_for_module.html
      * Module ansible.windows.win_wait_for
      * Module community.windows.win_wait_for_process

[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Wait 600 seconds for target connection to become reachable/usable
  ansible.builtin.wait_for_connection:

- name: Wait 300 seconds, but only start checking after 60 seconds
  ansible.builtin.wait_for_connection:
    delay: 60
    timeout: 300

# Wake desktops, wait for them to become ready and continue playbook
- hosts: all
  gather_facts: no
  tasks:
  - name: Send magic Wake-On-Lan packet to turn on individual systems
    community.general.wakeonlan:
      mac: '{{ mac }}'
      broadcast: 192.168.0.255
    delegate_to: localhost

  - name: Wait for system to become reachable
    ansible.builtin.wait_for_connection:

  - name: Gather facts for first time
    ansible.builtin.setup:

# Build a new VM, wait for it to become ready and continue playbook
- hosts: all
  gather_facts: no
  tasks:
  - name: Clone new VM, if missing
    community.vmware.vmware_guest:
      hostname: '{{ vcenter_ipaddress }}'
      name: '{{ inventory_hostname_short }}'
      template: Windows 2012R2
      customization:
        hostname: '{{ vm_shortname }}'
        runonce:
        - cmd.exe /c winrm.cmd quickconfig -quiet -force
    delegate_to: localhost

  - name: Wait for system to become reachable over WinRM, polling every 10 seconds
    ansible.builtin.wait_for_connection:
      timeout: 900
      sleep: 10

  - name: Gather facts for first time
    ansible.builtin.setup:

[1mRETURN VALUES:[0m

   elapsed  The number of seconds that elapsed waiting for the
            connection to appear.
        returned: always
        sample: 23.1
        type: float

