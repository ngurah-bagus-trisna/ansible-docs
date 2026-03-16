> MODULE [1mansible.builtin.include_role[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/include_role.py)

  Dynamically loads and executes a specified role as a task.
  May be used only where Ansible tasks are allowed - inside
  `pre_tasks', `tasks', or `post_tasks' play objects, or as a task
  inside a role.
  Task-level keywords, loops, and conditionals apply only to the
  `include_role' statement itself.
  To apply keywords to the tasks within the role, pass them using the
  `apply' option or use ansible.builtin.import_role instead.
  Ignores some keywords, like `until' and `retries'.
  This module is also supported for Windows targets.
  Does not work in handlers.

[1mOPTIONS[0m (red indicates it is required):

   allow_duplicates  Overrides the role's metadata setting to allow
                     using a role more than once with the same
                     parameters.
        default: true
        type: bool

   apply   Accepts a hash of task keywords (for example `tags',
           `become') that will be applied to all tasks within the
           included role.
        default: null

   defaults_from  File to load from a role's `defaults/' directory.
        default: main
        type: str

   handlers_from  File to load from a role's `handlers/' directory.
        default: main
        type: str

   [1mname[0m    The name of the role to be executed.
        type: str

   public  This option dictates whether the role's `vars' and
           `defaults' are exposed to the play. If set to `true' the
           variables will be available to tasks following the
           `include_role' task. This functionality differs from
           standard variable exposure for roles listed under the
           `roles' header or ansible.builtin.import_role as they are
           exposed to the play at playbook parsing time, and available
           to earlier roles and tasks as well.
        default: false
        type: bool

   rolespec_validate  Perform role argument spec validation if an
                      argument spec is defined.
        default: true
        type: bool

   tasks_from  File to load from a role's `tasks/' directory.
        default: main
        type: str

   vars_from  File to load from a role's `vars/' directory.
        default: main
        type: str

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

[1mNOTES:[0m
      * Handlers and are made available to the whole play.
      * After Ansible 2.4, you can use
        ansible.builtin.import_role for [1mstatic[0m behaviour
        and this action for [1mdynamic[0m one.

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
- ansible.builtin.include_role:
    name: myrole

- name: Run tasks/other.yaml instead of 'main'
  ansible.builtin.include_role:
    name: myrole
    tasks_from: other

- name: Pass variables to role
  ansible.builtin.include_role:
    name: myrole
  vars:
    rolevar1: value from task

- name: Use role in loop
  ansible.builtin.include_role:
    name: '{{ roleinputvar }}'
  loop:
    - '{{ roleinput1 }}'
    - '{{ roleinput2 }}'
  loop_control:
    loop_var: roleinputvar

- name: Conditional role
  ansible.builtin.include_role:
    name: myrole
  when: not idontwanttorun

- name: Apply tags to tasks within included file
  ansible.builtin.include_role:
    name: install
    apply:
      tags:
        - install
  tags:
    - always

