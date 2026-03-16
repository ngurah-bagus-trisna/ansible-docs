> MODULE [1mansible.builtin.include_vars[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/include_vars.py)

  Loads YAML/JSON variables dynamically from a file or directory,
  recursively, during task runtime.
  If loading a directory, the files are sorted alphabetically before
  being loaded.
  This module is also supported for Windows targets.
  To assign included variables to a different host than
  `inventory_hostname', use `delegate_to' and set
  `delegate_facts=yes'.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   depth   When using `dir', this module will, by default, recursively
           go through each sub directory and load up the variables. By
           explicitly setting the depth, this module will only go as
           deep as the depth.
        default: 0
        type: int

   dir     The directory name from which the variables should be
           loaded.
           If the path is relative and the task is inside a role, it
           will look inside the role's `vars/' subdirectory.
           If the path is relative and not inside a role, it will be
           parsed relative to the playbook.
        default: null
        type: path

   extensions  List of file extensions to read when using `dir'.
        default: [json, yaml, yml]
        elements: str
        type: list

   file    The file name from which variables should be loaded.
           If the path is relative, it will look for the file in
           `vars/' subdirectory of a role or relative to playbook.
        default: null
        type: path

   files_matching  Limit the files that are loaded within any
                   directory to this regular expression.
        default: null
        type: str

   free-form  This module allows you to specify the `file' option
              directly without any other options.
              There is no `free-form' option, this is just an
              indicator, see example below.
        default: null

   hash_behaviour  If set to `merge', merges existing hash variables
                   instead of overwriting them.
                   If omitted (`null'), the behavior falls back to the
                   global `hash_behaviour' configuration.
                   This option is self-contained and does not apply to
                   individual files in `dir'. You can use a loop to
                   apply `hash_behaviour' per file.
        choices: [replace, merge]
        default: null
        type: str

   ignore_files  List of file names to ignore.
        default: null
        elements: str
        type: list

   ignore_unknown_extensions  Ignore unknown file extensions within
                              the directory.
                              This allows users to specify a directory
                              containing vars files that are
                              intermingled with non-vars files
                              extension types (for example, a
                              directory with a README in it and vars
                              files).
        default: false
        type: bool

   name    The name of a variable into which assign the included vars.
           If omitted (`null') they will be made top level vars.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        details: While the action plugin does do some of the work it relies on the core engine
          to actually create the variables, that part cannot be overridden
        support: partial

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
        support: full

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        details:
        - while variable assignment can be delegated to a different host the execution context
          is always the current inventory_hostname
        - connection variables, if set at all, would reflect the host it would target, even
          if we are not connecting at all in this case
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mcore:[0m
        description: This is a 'core engine' feature and is not implemented like most task
          actions, so it is not overridable in any way via the plugin system.
        details: While parts of this action are implemented in core, other parts are still
          available as normal plugins and can be partially overridden
        support: partial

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

[1mSEE ALSO:[0m
      * Module ansible.builtin.set_fact
           The official documentation on the
           ansible.builtin.set_fact module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/set_fact_module.html
      * Ansible documentation [playbooks_delegation]
           More information related to task delegation.
           https://docs.ansible.com/ansible-core/2.20/#stq=playbooks_delegation&stp=1

[1mAUTHOR[0m: Allen Sanabria (@linuxdynasty)

[1mEXAMPLES:[0m
- name: Include vars of stuff.yaml into the 'stuff' variable (2.2).
  ansible.builtin.include_vars:
    file: stuff.yaml
    name: stuff

- name: Conditionally decide to load in variables into 'plans' when x is 0, otherwise do not. (2.2)
  ansible.builtin.include_vars:
    file: contingency_plan.yaml
    name: plans
  when: x == 0

- name: Load a variable file based on the OS type, or a default if not found. Using free-form to specify the file.
  ansible.builtin.include_vars: "{{ lookup('ansible.builtin.first_found', params) }}"
  vars:
    params:
      files:
        - '{{ansible_distribution}}.yaml'
        - '{{ansible_os_family}}.yaml'
        - default.yaml
      paths:
        - 'vars'

- name: Bare include (free-form)
  ansible.builtin.include_vars: myvars.yaml

- name: Include all .json and .jsn files in vars/all and all nested directories (2.3)
  ansible.builtin.include_vars:
    dir: vars/all
    extensions:
      - 'json'
      - 'jsn'

- name: Include all default extension files in vars/all and all nested directories and save the output in test. (2.2)
  ansible.builtin.include_vars:
    dir: vars/all
    name: test

- name: Include default extension files in vars/services (2.2)
  ansible.builtin.include_vars:
    dir: vars/services
    depth: 1

- name: Include only files matching bastion.yaml (2.2)
  ansible.builtin.include_vars:
    dir: vars
    files_matching: bastion.yaml

- name: Include all .yaml files except bastion.yaml (2.3)
  ansible.builtin.include_vars:
    dir: vars
    ignore_files:
      - 'bastion.yaml'
    extensions:
      - 'yaml'

- name: Ignore warnings raised for files with unknown extensions while loading (2.7)
  ansible.builtin.include_vars:
    dir: vars
    ignore_unknown_extensions: True
    extensions:
      - ''
      - 'yaml'
      - 'yml'
      - 'json'

[1mRETURN VALUES:[0m

   ansible_facts  Variables that were included and their values
        returned: success
        sample:
          variable: value
        type: dict

   ansible_included_var_files  A list of files that were successfully
                               included
        returned: success
        sample: [/path/to/file.json, /path/to/file.yaml]
        type: list

