> MODULE [1mansible.builtin.include_tasks[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/include_tasks.py)

  Includes a file with a list of tasks to be executed in the current
  playbook.

[1mOPTIONS[0m (red indicates it is required):

   apply   Accepts a hash of task keywords (for example `tags',
           `become') that will be applied to the tasks within the
           include.
        default: null
        type: str

   file    Specifies the name of the file that lists tasks to add to
           the current playbook.
        default: null
        type: str

   free-form  Specifies the name of the imported file directly without
              any other option `- include_tasks: file.yml'.
              Is the equivalent of specifying an argument for the
              `file' parameter.
              Most keywords, including loop, with_items, and
              conditionals, apply to this statement unlike
              ansible.builtin.import_tasks.
              The do-until loop is not supported.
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
          includes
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
        support: none

        [4mbypass_task_loop:[0m
        description: These tasks ignore the `loop' and `with_' keywords
        support: none

        [4mcore:[0m
        description: This is a 'core engine' feature and is not implemented like most task
          actions, so it is not overridable in any way via the plugin system.
        support: full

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
        details: Tags are interpreted by this action but are not automatically inherited by
          the include tasks, see `apply'
        support: full

[1mSEE ALSO:[0m
      * Module ansible.builtin.import_playbook
           The official documentation on the
           ansible.builtin.import_playbook module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/import_playbook_module.html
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
      ansible.builtin.include_tasks:
        file: stuff.yaml

    - ansible.builtin.debug:
        msg: task10

- hosts: all
  tasks:
    - ansible.builtin.debug:
        msg: task1

    - name: Include task list in play only if the condition is true
      ansible.builtin.include_tasks: "{{ hostvar }}.yaml"
      when: hostvar is defined

- name: Apply tags to tasks within included file
  ansible.builtin.include_tasks:
    file: install.yml
    apply:
      tags:
        - install
  tags:
    - always

- name: Apply tags to tasks within included file when using free-form
  ansible.builtin.include_tasks: install.yml
  args:
    apply:
      tags:
        - install
  tags:
    - always

