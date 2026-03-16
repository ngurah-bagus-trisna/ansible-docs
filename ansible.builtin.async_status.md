> MODULE [1mansible.builtin.async_status[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/async_status.py)

  This module gets the status of an asynchronous task.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   [1mjid[0m     Job or task identifier
        type: str

   mode    If `status', obtain the status.
           If `cleanup', clean up the async job cache (by default in
           `~/.ansible_async/') for the specified job `jid', without
           waiting for it to finish.
        choices: [cleanup, status]
        default: status
        type: str

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full
        version_added: '2.17'
        version_added_collection: ansible.builtin

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix, windows
        support: full

[1mNOTES:[0m
      * The `started' and `finished' return values were updated
        to return `True' or `False' instead of `1' or `0' in
        ansible-core 2.19.

[1mSEE ALSO:[0m
      * Ansible documentation [playbooks_async]
           Detailed information on how to use asynchronous
           actions and polling.
           https://docs.ansible.com/ansible-core/2.20/#stq=playbooks_async&stp=1

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
---
- name: Asynchronous dnf task
  ansible.builtin.dnf:
    name: docker-io
    state: present
  async: 1000
  poll: 0
  register: dnf_sleeper

- name: Wait for asynchronous job to end
  ansible.builtin.async_status:
    jid: '{{ dnf_sleeper.ansible_job_id }}'
  register: job_result
  until: job_result is finished
  retries: 100
  delay: 10

- name: Clean up async file
  ansible.builtin.async_status:
    jid: '{{ dnf_sleeper.ansible_job_id }}'
    mode: cleanup

[1mRETURN VALUES:[0m

   ansible_job_id  The asynchronous job id
        returned: success
        sample: '360874038559.4169'
        type: str

   erased  Path to erased job file
        returned: when file is erased
        type: str

   finished  Whether the asynchronous job has finished or not
        returned: always
        sample: true
        type: bool

   started  Whether the asynchronous job has started or not
        returned: always
        sample: true
        type: bool

   stderr  Any errors returned by async_wrapper
        returned: always
        type: str

   stdout  Any output returned by async_wrapper
        returned: always
        type: str

