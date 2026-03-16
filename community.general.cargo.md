> MODULE [1mcommunity.general.cargo[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/cargo.py)

  Manage Rust packages with cargo.

[1mOPTIONS[0m (red indicates it is required):

   directory  Path to the source directory to install the Rust package
              from.
              This is only used when installing packages.
        default: null
        type: path

   executable  Path to the `cargo' installed in the system.
               If not specified, the module will look `cargo' in
               `PATH'.
        default: null
        type: path

   locked  Install with locked dependencies.
           This is only used when installing packages.
        default: false
        type: bool

   [1mname[0m    The name of a Rust package to install.
        elements: str
        type: list

   path    The base path where to install the Rust packages. Cargo
           automatically appends `/bin'. In other words, `/usr/local'
           will become `/usr/local/bin'.
        default: null
        type: path

   state   The state of the Rust package.
        choices: [present, absent, latest]
        default: present
        type: str

   version  The version to install. If `name' contains multiple
            values, the module will try to install all of them in this
            version.
        default: null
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

[1mREQUIREMENTS:[0m  cargo installed


[1mAUTHOR[0m: Radek Sprta (@radek-sprta)

[1mEXAMPLES:[0m
- name: Install "ludusavi" Rust package
  community.general.cargo:
    name: ludusavi

- name: Install "ludusavi" Rust package with locked dependencies
  community.general.cargo:
    name: ludusavi
    locked: true

- name: Install "ludusavi" Rust package in version 0.10.0
  community.general.cargo:
    name: ludusavi
    version: '0.10.0'

- name: Install "ludusavi" Rust package to global location
  community.general.cargo:
    name: ludusavi
    path: /usr/local

- name: Remove "ludusavi" Rust package
  community.general.cargo:
    name: ludusavi
    state: absent

- name: Update "ludusavi" Rust package its latest version
  community.general.cargo:
    name: ludusavi
    state: latest

- name: Install "ludusavi" Rust package from source directory
  community.general.cargo:
    name: ludusavi
    directory: /path/to/ludusavi/source

