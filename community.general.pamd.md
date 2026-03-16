> MODULE [1mcommunity.general.pamd[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pamd.py)

  Edit PAM service's type, control, module path and module arguments.
  In order for a PAM rule to be modified, the type, control and
  module_path must match an existing rule. See man(5) pam.d for
  details.

[1mOPTIONS[0m (red indicates it is required):

   backup  Create a backup file including the timestamp information so
           you can get the original file back if you somehow clobbered
           it incorrectly.
        default: false
        type: bool

   [1mcontrol[0m  The control of the PAM rule being modified.
            This may be a complicated control with brackets. If this
            is the case, be sure to put "[bracketed controls]" in
            quotes.
            The `type', `control', and `module_path' options all must
            match a rule to be modified.
        type: str

   module_arguments  When `state=updated', the `module_arguments' will
                     replace existing module_arguments.
                     When `state=args_absent' args matching those
                     listed in `module_arguments' will be removed.
                     When `state=args_present' any args listed in
                     `module_arguments' are added if missing from the
                     existing rule.
                     Furthermore, if the module argument takes a value
                     denoted by `=', the value will be changed to that
                     specified in module_arguments.
        default: null
        elements: str
        type: list

   [1mmodule_path[0m  The module path of the PAM rule being modified.
                The `type', `control', and `module_path' options all
                must match a rule to be modified.
        type: str

   [1mname[0m    The name generally refers to the PAM service file to
           change, for example system-auth.
        type: str

   new_control  The new control to assign to the new rule.
        default: null
        type: str

   new_module_path  The new module path to be assigned to the new
                    rule.
        default: null
        type: str

   new_type  The new type to assign to the new rule.
        choices: [account, -account, auth, -auth, password, -password, session, -session]
        default: null
        type: str

   path    This is the path to the PAM service files.
        default: /etc/pam.d
        type: path

   state   The default of `updated' will modify an existing rule if
           type, control and module_path all match an existing rule.
           With `before', the new rule will be inserted before a rule
           matching type, control and module_path.
           Similarly, with `after', the new rule will be inserted
           after an existing rulematching type, control and
           module_path.
           With either `before' or `after' `new_type', `new_control',
           and `new_module_path' must all be specified.
           If state is `args_absent' or `args_present', `new_type',
           `new_control', and `new_module_path' will be ignored.
           State `absent' will remove the rule.
        choices: [absent, before, after, args_absent, args_present, updated]
        default: updated
        type: str

   [1mtype[0m    The type of the PAM rule being modified.
           The `type', `control', and `module_path' options all must
           match a rule to be modified.
        choices: [account, -account, auth, -auth, password, -password, session, -session]
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * This module does not handle authselect profiles.

[1mAUTHOR[0m: Kenneth D. Evensen (@kevensen)

[1mEXAMPLES:[0m
- name: Update pamd rule's control in /etc/pam.d/system-auth
  community.general.pamd:
    name: system-auth
    type: auth
    control: required
    module_path: pam_faillock.so
    new_control: sufficient

- name: Update pamd rule's complex control in /etc/pam.d/system-auth
  community.general.pamd:
    name: system-auth
    type: session
    control: '[success=1 default=ignore]'
    module_path: pam_succeed_if.so
    new_control: '[success=2 default=ignore]'

- name: Insert a new rule before an existing rule
  community.general.pamd:
    name: system-auth
    type: auth
    control: required
    module_path: pam_faillock.so
    new_type: auth
    new_control: sufficient
    new_module_path: pam_faillock.so
    state: before

- name: Insert a new rule pam_wheel.so with argument 'use_uid' after an existing rule pam_rootok.so
  community.general.pamd:
    name: su
    type: auth
    control: sufficient
    module_path: pam_rootok.so
    new_type: auth
    new_control: required
    new_module_path: pam_wheel.so
    module_arguments: 'use_uid'
    state: after

- name: Remove module arguments from an existing rule
  community.general.pamd:
    name: system-auth
    type: auth
    control: required
    module_path: pam_faillock.so
    module_arguments: ''
    state: updated

- name: Replace all module arguments in an existing rule
  community.general.pamd:
    name: system-auth
    type: auth
    control: required
    module_path: pam_faillock.so
    module_arguments: 'preauth silent deny=3 unlock_time=604800 fail_interval=900'
    state: updated

- name: Remove specific arguments from a rule
  community.general.pamd:
    name: system-auth
    type: session
    control: '[success=1 default=ignore]'
    module_path: pam_succeed_if.so
    module_arguments: crond,quiet
    state: args_absent

- name: Ensure specific arguments are present in a rule
  community.general.pamd:
    name: system-auth
    type: session
    control: '[success=1 default=ignore]'
    module_path: pam_succeed_if.so
    module_arguments: crond,quiet
    state: args_present

- name: Ensure specific arguments are present in a rule (alternative)
  community.general.pamd:
    name: system-auth
    type: session
    control: '[success=1 default=ignore]'
    module_path: pam_succeed_if.so
    module_arguments:
      - crond
      - quiet
    state: args_present

- name: Module arguments requiring commas must be listed as a Yaml list
  community.general.pamd:
    name: special-module
    type: account
    control: required
    module_path: pam_access.so
    module_arguments:
      - listsep=,
    state: args_present

- name: Update specific argument value in a rule
  community.general.pamd:
    name: system-auth
    type: auth
    control: required
    module_path: pam_faillock.so
    module_arguments: 'fail_interval=300'
    state: args_present

- name: Add pam common-auth rule for duo
  community.general.pamd:
    name: common-auth
    new_type: auth
    new_control: '[success=1 default=ignore]'
    new_module_path: '/lib64/security/pam_duo.so'
    state: after
    type: auth
    module_path: pam_sss.so
    control: 'requisite'

[1mRETURN VALUES:[0m

   backupdest  The file name of the backup file, if created.
        returned: success
        type: str

   change_count  How many rules were changed.
        returned: success
        sample: 1
        type: int

