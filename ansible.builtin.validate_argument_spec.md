> MODULE [1mansible.builtin.validate_argument_spec[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/validate_argument_spec.py)

  This module validates role arguments with a defined argument
  specification.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   [1margument_spec[0m  A dictionary like AnsibleModule argument_spec.
                  See the `options' parameter for the specification
                  format.

   provided_arguments  A dictionary of the arguments that will be
                       validated according to argument_spec.
        default: null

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
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: all
        support: N/A

[1mNOTES:[0m
      * It is unnecessary to call this module explicitly if the
        role contains an argument spec.

[1mAUTHOR[0m: Ansible Core Team

[1mEXAMPLES:[0m
- name: verify vars needed for this task file are present when included
  ansible.builtin.validate_argument_spec:
    argument_spec: '{{ required_data }}'
  vars:
    required_data:
      # unlike spec file, just put the options in directly
      stuff:
        description: stuff
        type: str
        choices: ['who', 'knows', 'what']
        default: what
      but:
        description: i guess we need one
        type: str
        required: true


- name: verify vars needed for this task file are present when included, with spec from a spec file
  ansible.builtin.validate_argument_spec:
    argument_spec: "{{ (lookup('ansible.builtin.file', 'myargspec.yml') | from_yaml )['specname']['options'] }}"


- name: verify vars needed for next include and not from inside it, also with params i'll only define there
  block:
    - ansible.builtin.validate_argument_spec:
        argument_spec: "{{ lookup('ansible.builtin.file', 'nakedoptions.yml') }}"
        provided_arguments:
          but: "that i can define on the include itself, like in it's `vars:` keyword"

    - name: the include itself
      vars:
        stuff: knows
        but: nobuts!

[1mRETURN VALUES:[0m

   argument_errors  A list of arg validation errors.
        elements: str
        returned: failure
        sample: [error message 1, error message 2]
        type: list

   argument_spec_data  A dict of the data from the 'argument_spec'
                       arg.
        returned: failure
        sample:
          some_arg:
            type: str
          some_other_arg:
            required: true
            type: int
        type: dict

   validate_args_context  A dict of info about where
                          validate_args_spec was used
        returned: always
        sample:
          argument_spec_name: main
          name: my_role
          path: /home/user/roles/my_role/
          type: role
        type: dict

