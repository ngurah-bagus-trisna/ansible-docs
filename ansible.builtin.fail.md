> MODULE [1mansible.builtin.fail[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/fail.py)

  This module fails the progress with a custom message.
  It can be useful for bailing out when a certain condition is met
  using `when'.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   msg     The customized message used for failing execution.
           If omitted, fail will simply bail out with a generic
           message.
        default: Failed as requested from task
        type: str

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

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        details: Aside from `register' and/or in combination with `delegate_facts', it has
          little effect.
        support: partial

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: all
        support: N/A

[1mSEE ALSO:[0m
      * Module ansible.builtin.assert
           The official documentation on the
           ansible.builtin.assert module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/assert_module.html
      * Module ansible.builtin.debug
           The official documentation on the
           ansible.builtin.debug module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/debug_module.html
      * Module ansible.builtin.meta
           The official documentation on the
           ansible.builtin.meta module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/meta_module.html

[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Example using fail and when together
  ansible.builtin.fail:
    msg: The system may not be provisioned according to the CMDB status.
  when: cmdb_status != "to-be-staged"

