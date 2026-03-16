> MODULE [1mcommunity.general.pipx_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pipx_info.py)

  Retrieve details about Python applications installed in isolated
  virtualenvs using pipx.

[1mOPTIONS[0m (red indicates it is required):

   executable  Path to the `pipx' installed in the system.
               If not specified, the module will use `python -m pipx'
               to run the tool, using the same Python interpreter as
               ansible itself.
        default: null
        type: path

   global  The module will pass the `--global' argument to `pipx', to
           execute actions in global scope.
           The `--global' is only available in `pipx>=1.6.0', so make
           sure to have a compatible version when using this option.
           Moreover, a nasty bug with `--global' was fixed in
           `pipx==1.7.0', so it is strongly recommended you used that
           version or newer.
        default: false
        type: bool

   include_deps  Include dependent packages in the output.
        default: false
        type: bool

   include_injected  Include injected packages in the output.
        default: false
        type: bool

   include_raw  Returns the raw output of `pipx list --json'.
                The raw output is not affected by `include_deps' or
                `include_injected'.
        default: false
        type: bool

   name    Name of an application installed with `pipx'.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * This module requires `pipx' version 0.16.2.1 or above.
        From community.general 11.0.0 onwards, the module will
        require `pipx>=1.7.0'.
      * Please note that `pipx' requires Python 3.6 or above.
      * This module does not install the `pipx' python package,
        however that can be easily done with the module
        ansible.builtin.pip.
      * This module does not require `pipx' to be in the shell
        `PATH', but it must be loadable by Python as a module.
      * This module will honor `pipx' environment variables such
        as but not limited to `PIPX_HOME' and `PIPX_BIN_DIR'
        passed using the environment Ansible keyword.

[1mSEE ALSO:[0m
      * `pipx' command manual page
           Manual page for the command.
           https://pipx.pypa.io/latest/docs/

[1mAUTHOR[0m: Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: retrieve all installed applications
  community.general.pipx_info: {}

- name: retrieve all installed applications, include dependencies and injected packages
  community.general.pipx_info:
    include_deps: true
    include_injected: true

- name: retrieve application tox
  community.general.pipx_info:
    name: tox
    include_deps: true

- name: retrieve application ansible-lint, include dependencies
  community.general.pipx_info:
    name: ansible-lint
    include_deps: true

[1mRETURN VALUES:[0m

   application  The list of installed applications.
        elements: dict
        returned: success
        type: list
        contains:

           dependencies  The dependencies of the installed
                         application, when `include_deps=true'.
          elements: str
          returned: success
          sample: [virtualenv]
          type: list

           injected  The injected packages for the installed
                     application, when `include_injected=true'.
          returned: success
          sample:
            licenses: 0.6.1
          type: dict

           name  The name of the installed application.
          returned: success
          sample: tox
          type: str

           pinned  Whether the installed application is pinned or not.
                   When using `pipx<=1.6.0', this returns `null'.
          returned: success
          sample:
            pinned: true
          type: bool
          added in: version 10.0.0 of community.general

           version  The version of the installed application.
          returned: success
          sample: 3.24.0
          type: str

   cmd     Command executed to obtain the list of installed
           applications.
        elements: str
        returned: success
        sample: [/usr/bin/python3.10, -m, pipx, list, --include-injected, --json]
        type: list

   raw_output  The raw output of the `pipx list' command, when
               `include_raw=true'. Used for debugging.
        returned: success
        type: dict

   version  Version of pipx.
        returned: always
        sample: 1.7.1
        type: str

