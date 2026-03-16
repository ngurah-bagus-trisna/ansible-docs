> MODULE [1mansible.builtin.assert[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/assert.py)

  This module asserts that given expressions are true with an optional
  custom message.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   fail_msg  The customized message used for a failing assertion.
             This argument was called `msg' before Ansible 2.7, now it
             is renamed to `fail_msg' with alias `msg'.
        aliases: [msg]
        default: null
        type: str

   quiet   Set this to `true' to avoid verbose output.
        default: false
        type: bool

   success_msg  The customized message used for a successful
                assertion.
        default: null
        type: str

   [1mthat[0m    A list of string expressions of the same form that can be
           passed to the `when' statement.
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

        [4mbecome:[0m
        description: Is usable alongside become keywords
        support: none

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: none

        [4mconnection:[0m
        description: Uses the target's configured connection information to execute code on
          it
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        details: Aside from `register' and/or in combination with `delegate_facts', it has
          little effect.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: all
        support: N/A

[1mSEE ALSO:[0m
      * Module ansible.builtin.debug
           The official documentation on the
           ansible.builtin.debug module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/debug_module.html
      * Module ansible.builtin.fail
           The official documentation on the
           ansible.builtin.fail module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/fail_module.html
      * Module ansible.builtin.meta
           The official documentation on the
           ansible.builtin.meta module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/meta_module.html

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: A single condition can be supplied as string instead of list
  ansible.builtin.assert:
    that: "ansible_os_family != 'RedHat'"

- name: Use yaml multiline strings to ease escaping
  ansible.builtin.assert:
    that:
      - "'foo' in some_command_result.stdout"
      - number_of_the_counting == 3
      - >
        "reject" not in some_command_result.stderr

- name: After version 2.7 both O(msg) and O(fail_msg) can customize failing assertion message
  ansible.builtin.assert:
    that:
      - my_param <= 100
      - my_param >= 0
    fail_msg: "'my_param' must be between 0 and 100"
    success_msg: "'my_param' is between 0 and 100"

- name: Please use O(msg) when ansible version is smaller than 2.7
  ansible.builtin.assert:
    that:
      - my_param <= 100
      - my_param >= 0
    msg: "'my_param' must be between 0 and 100"

- name: Use quiet to avoid verbose output
  ansible.builtin.assert:
    that:
      - my_param <= 100
      - my_param >= 0
    quiet: true

