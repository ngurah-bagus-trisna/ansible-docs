> MODULE [1mcommunity.general.pipx[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pipx.py)

  Manage Python applications installed in isolated virtualenvs using
  pipx.

[1mOPTIONS[0m (red indicates it is required):

   editable  Install the project in editable mode.
        default: false
        type: bool

   executable  Path to the `pipx' installed in the system.
               If not specified, the module will use `python -m pipx'
               to run the tool, using the same Python interpreter as
               ansible itself.
        default: null
        type: path

   force   Force modification of the application's virtual
           environment. See `pipx' for details.
           Only used when `state=install', `state=upgrade',
           `state=upgrade_all', `state=latest', or `state=inject'.
        default: false
        type: bool

   global  The module will pass the `--global' argument to `pipx', to
           execute actions in global scope.
           The `--global' is only available in `pipx>=1.6.0', so make
           sure to have a compatible version when using this option.
           Moreover, a nasty bug with `--global' was fixed in
           `pipx==1.7.0', so it is strongly recommended you used that
           version or newer.
        default: false
        type: bool

   include_injected  Upgrade the injected packages along with the
                     application.
                     Only used when `state=upgrade',
                     `state=upgrade_all', or `state=latest'.
                     This is used with `state=upgrade' and
                     `state=latest' since community.general 6.6.0.
        default: false
        type: bool

   index_url  Base URL of Python Package Index.
              Only used when `state=install', `state=upgrade',
              `state=latest', or `state=inject'.
        default: null
        type: str

   inject_packages  Packages to be injected into an existing virtual
                    environment.
                    Only used when `state=inject'.
        default: null
        elements: str
        type: list

   install_apps  Add apps from the injected packages.
                 Only used when `state=inject'.
        default: false
        type: bool

   install_deps  Include applications of dependent packages.
                 Only used when `state=install', `state=latest', or
                 `state=inject'.
        default: false
        type: bool

   name    The name of the application. In `pipx' documentation it is
           also referred to as the name of the virtual environment
           where the application will be installed.
           If `name' is a simple package name without version
           specifiers, then that name is used as the Python package
           name to be installed.
           Use `source' for passing package specifications or
           installing from URLs or directories.
        default: null
        type: str

   pip_args  Arbitrary arguments to pass directly to `pip'.
        default: null
        type: str

   python  Python version to be used when creating the application
           virtual environment. Must be 3.6+.
           Only used when `state=install', `state=latest',
           `state=reinstall', or `state=reinstall_all'.
        default: null
        type: str

   source  Source for the package. This option is used when
           `state=install' or `state=latest', and it is ignored with
           other states.
           Use `source' when installing a Python package with version
           specifier, or from a local path, from a VCS URL or
           compressed file.
           The value of this option is passed as-is to `pipx'.
           `name' is still required when using `source' to establish
           the application name without fetching the package from a
           remote source.
        default: null
        type: str

   spec_metadata  Spec metadata file for `state=install_all'.
                  This content of the file is usually generated with
                  `pipx list --json', and it can be obtained with
                  community.general.pipx_info with `include_raw=true'
                  (of module community.general.pipx_info) and
                  obtaining the content from the `raw_output' (of
                  module community.general.pipx_info).
        default: null
        type: path

   state   Desired state for the application.
           The states `present' and `absent' are aliases to `install'
           and `uninstall', respectively.
           The state `latest' is equivalent to executing the task
           twice, with state `install' and then `upgrade'. It was
           added in community.general 5.5.0.
           The states `install_all', `uninject', `upgrade_shared',
           `pin' and `unpin' are only available in `pipx>=1.6.0', make
           sure to have a compatible version when using this option.
           These states have been added in community.general 9.4.0.
        choices: [present, absent, install, install_all, uninstall, uninstall_all, inject, uninject,
          upgrade, upgrade_shared, upgrade_all, reinstall, reinstall_all, latest, pin, unpin]
        default: install
        type: str

   suffix  Optional suffix for virtual environment and executable
           names.
           [1mWarning:[0m `pipx' documentation states this is an
           [1mexperimental[0m feature subject to change.
        default: null
        type: str

   system_site_packages  Give application virtual environment access
                         to the system site-packages directory.
                         Only used when `state=install' or
                         `state=latest'.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

[1mNOTES:[0m
      * This first implementation does not verify whether a
        specified version constraint has been installed or not.
        Hence, when using version operators, `pipx' module will
        always try to execute the operation, even when the
        application was previously installed. This feature will
        be added in the future.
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
- name: Install tox
  community.general.pipx:
    name: tox

- name: Install tox from git repository
  community.general.pipx:
    name: tox
    source: git+https://github.com/tox-dev/tox.git

- name: Upgrade tox
  community.general.pipx:
    name: tox
    state: upgrade

- name: Reinstall black with specific Python version
  community.general.pipx:
    name: black
    state: reinstall
    python: 3.7

- name: Uninstall pycowsay
  community.general.pipx:
    name: pycowsay
    state: absent

- name: Install multiple packages from list
  vars:
    pipx_packages:
      - pycowsay
      - black
      - tox
  community.general.pipx:
    name: "{{ item }}"
    state: latest
  with_items: "{{ pipx_packages }}"

[1mRETURN VALUES:[0m

   version  Version of pipx.
        returned: always
        sample: 1.7.1
        type: str

