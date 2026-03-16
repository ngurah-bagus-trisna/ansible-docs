> MODULE [1mansible.builtin.debug[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/debug.py)

  This module prints statements during execution and can be useful for
  debugging variables or expressions without necessarily halting the
  playbook.
  Useful for debugging together with the `when:' directive.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   msg     The customized message that is printed. If omitted, prints
           a generic message.
        default: Hello world!
        type: str

   var     A variable name to debug.
           Mutually exclusive with the `msg' option.
           Be aware that this option already runs in Jinja2 context
           and has an implicit `{{ }}' wrapping, so you should not be
           using Jinja2 delimiters unless you are looking for double
           interpolation.
        default: null
        type: str

   verbosity  A number that controls when the debug is run, if you set
              to 3 it will only run debug when -vvv or above.
        default: 0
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

        [4mbecome:[0m
        description: Is usable alongside become keywords
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mconnection:[0m
        description: Uses the target's configured connection information to execute code on
          it
        support: none

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        details: Aside from `register' and/or in combination with `delegate_facts', it has
          little effect.
        support: partial

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: all
        support: full

[1mSEE ALSO:[0m
      * Module ansible.builtin.assert
           The official documentation on the
           ansible.builtin.assert module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/assert_module.html
      * Module ansible.builtin.fail
           The official documentation on the
           ansible.builtin.fail module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/fail_module.html

[1mAUTHOR[0m: Dag Wieers (@dagwieers), Michael DeHaan

[1mEXAMPLES:[0m
- name: Print the gateway for each host when defined
  ansible.builtin.debug:
    msg: System {{ inventory_hostname }} has gateway {{ ansible_default_ipv4.gateway }}
  when: ansible_default_ipv4.gateway is defined

- name: Get uptime information
  ansible.builtin.shell: /usr/bin/uptime
  register: result

- name: Print return information from the previous task
  ansible.builtin.debug:
    var: result
    verbosity: 2

- name: Display all variables/facts known for a host
  ansible.builtin.debug:
    var: hostvars[inventory_hostname]
    verbosity: 4

- name: Prints two lines of messages, but only if there is an environment value set
  ansible.builtin.debug:
    msg:
    - "Provisioning based on YOUR_KEY which is: {{ lookup('ansible.builtin.env', 'YOUR_KEY') }}"
    - "These servers were built using the password of '{{ password_used }}'. Please retain this for later use."

