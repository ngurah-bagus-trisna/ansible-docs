> MODULE [1mansible.builtin.group_by[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/group_by.py)

  Use facts to create ad-hoc groups that can be used later in a
  playbook.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   [1mkey[0m     The variables whose values will be used as groups.
        type: str

   parents  The list of the parent groups.
        default: all
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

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

        [4mbypass_task_loop:[0m
        description: These tasks ignore the `loop' and `with_' keywords
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: While this makes no changes to target systems the 'in memory' inventory will
          still be altered
        support: partial

        [4mcore:[0m
        description: This is a 'core engine' feature and is not implemented like most task
          actions, so it is not overridable in any way via the plugin system.
        details: While parts of this action are implemented in core, other parts are still
          available as normal plugins and can be partially overridden
        support: partial

        [4mconnection:[0m
        description: Uses the target's configured connection information to execute code on
          it
        support: none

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

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

        [4mignore_conditional:[0m
        description: The action is not subject to conditional execution so it will ignore
          the `when:' keyword
        support: none

        [4muntil:[0m
        description: Denotes if this action obeys until/retry/poll keywords
        support: none

        [4mtags:[0m
        description: Allows for the 'tags' keyword to control the selection of this action
          for execution
        support: full

[1mNOTES:[0m
      * Spaces in group names are converted to dashes '-'.
      * Though this module does not change the remote host, we
        do provide 'changed' status as it can be useful for
        those trying to track inventory changes.

[1mSEE ALSO:[0m
      * Module ansible.builtin.add_host
           The official documentation on the
           ansible.builtin.add_host module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/add_host_module.html

[1mAUTHOR[0m: Jeroen Hoekx (@jhoekx)

[1mEXAMPLES:[0m
- name: Create groups based on the machine architecture
  ansible.builtin.group_by:
    key: machine_{{ ansible_machine }}

- name: Create groups like 'virt_kvm_host'
  ansible.builtin.group_by:
    key: virt_{{ ansible_virtualization_type }}_{{ ansible_virtualization_role }}

- name: Create nested groups
  ansible.builtin.group_by:
    key: el{{ ansible_distribution_major_version }}-{{ ansible_architecture }}
    parents:
      - el{{ ansible_distribution_major_version }}

- name: Add all active hosts to a static group
  ansible.builtin.group_by:
    key: done

