> MODULE [1mansible.builtin.import_playbook[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/import_playbook.py)

  Includes a file with a list of plays to be executed.
  Files with a list of plays can only be included at the top level.
  You cannot use this action inside a play.

[1mOPTIONS[0m (red indicates it is required):

   free-form  The name of the imported playbook is specified directly
              without any other option.
        default: null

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
        platforms: all
        support: N/A

        [4mbecome:[0m
        description: Is usable alongside become keywords
        support: none

        [4mconnection:[0m
        description: Uses the target's configured connection information to execute code on
          it
        support: none

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        details: Since there are no connection nor facts, there is no sense in delegating
          imports
        support: none

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        details: While this action executes locally on the controller it is not governed by
          an action plugin
        support: none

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
        details: While the import can be host specific and runs per host it is not dealing
          with all available host variables, use an include instead for those cases
        support: partial

        [4mbypass_task_loop:[0m
        description: These tasks ignore the `loop' and `with_' keywords
        details: The task itself is not looped, but the loop is applied to each imported task
        support: partial

        [4mcore:[0m
        description: This is a 'core engine' feature and is not implemented like most task
          actions, so it is not overridable in any way via the plugin system.
        support: full

        [4mignore_conditional:[0m
        description: The action is not subject to conditional execution so it will ignore
          the `when:' keyword
        details: While the action itself will ignore the conditional, it will be inherited
          by the imported tasks themselves
        support: none

        [4muntil:[0m
        description: Denotes if this action obeys until/retry/poll keywords
        support: none

        [4mtags:[0m
        description: Allows for the 'tags' keyword to control the selection of this action
          for execution
        details: Tags are not interpreted for this action, they are applied to the imported
          tasks
        support: full

[1mNOTES:[0m
      * This is a core feature of Ansible, rather than a module,
        and cannot be overridden like a module.

[1mSEE ALSO:[0m
      * Module ansible.builtin.import_role
           The official documentation on the
           ansible.builtin.import_role module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/import_role_module.html
      * Module ansible.builtin.import_tasks
           The official documentation on the
           ansible.builtin.import_tasks module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/import_tasks_module.html
      * Module ansible.builtin.include_role
           The official documentation on the
           ansible.builtin.include_role module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/include_role_module.html
      * Module ansible.builtin.include_tasks
           The official documentation on the
           ansible.builtin.include_tasks module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/include_tasks_module.html
      * Ansible documentation [playbooks_reuse]
           More information related to including and importing
           playbooks, roles and tasks.
           https://docs.ansible.com/ansible-core/2.20/#stq=playbooks_reuse&stp=1

[1mAUTHOR[0m: Ansible Core Team (@ansible)

[1mEXAMPLES:[0m
- hosts: localhost
  tasks:
    - ansible.builtin.debug:
        msg: play1

- name: Include a play after another play
  ansible.builtin.import_playbook: otherplays.yaml

- name: Set variables on an imported playbook
  ansible.builtin.import_playbook: otherplays.yml
  vars:
    service: httpd

- name: Include a playbook from a collection
  ansible.builtin.import_playbook: my_namespace.my_collection.my_playbook

- name: This DOES NOT WORK
  hosts: all
  tasks:
    - ansible.builtin.debug:
        msg: task1

    - name: This fails because I'm inside a play already
      ansible.builtin.import_playbook: stuff.yaml

