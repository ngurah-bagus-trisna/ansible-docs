> MODULE [1mansible.builtin.import_tasks[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/import_tasks.py)

  Imports a list of tasks to be added to the current playbook for
  subsequent execution.

[1mOPTIONS[0m (red indicates it is required):

   file    Specifies the name of the file that lists tasks to add to
           the current playbook.
        default: null
        type: str

   free-form  Specifies the name of the imported file directly without
              any other option `- import_tasks: file.yml'.
              Most keywords, including loops and conditionals, only
              apply to the imported tasks, not to this statement
              itself.
              If you need any of those to apply, use
              ansible.builtin.include_tasks instead.
        default: null

[1mATTRIBUTES:[0m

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
        and cannot be overridden like a module

[1mSEE ALSO:[0m
      * Module ansible.builtin.import_playbook
           The official documentation on the
           ansible.builtin.import_playbook module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/import_playbook_module.html
      * Module ansible.builtin.import_role
           The official documentation on the
           ansible.builtin.import_role module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/import_role_module.html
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
- hosts: all
  tasks:
    - ansible.builtin.debug:
        msg: task1

    - name: Include task list in play
      ansible.builtin.import_tasks:
        file: stuff.yaml

    - ansible.builtin.debug:
        msg: task10

- hosts: all
  tasks:
    - ansible.builtin.debug:
        msg: task1

    - name: Apply conditional to all imported tasks
      ansible.builtin.import_tasks: stuff.yaml
      when: hostvar is defined

