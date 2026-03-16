> MODULE [1mcommunity.general.bower[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bower.py)

  Manage bower packages with `bower'.

[1mOPTIONS[0m (red indicates it is required):

   name    The name of a bower package to install.
        default: null
        type: str

   offline  Install packages from local cache, if the packages were
            installed before.
        default: false
        type: bool

   [1mpath[0m    The base path where to install the bower packages.
        type: path

   production  Install with `--production' flag.
        default: false
        type: bool

   relative_execpath  Relative path to bower executable from install
                      path.
        default: null
        type: path

   state   The state of the bower package.
        choices: [present, absent, latest]
        default: present
        type: str

   version  The version to be installed.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Michael Warkentin (@mwarkentin)

[1mEXAMPLES:[0m
- name: Install "bootstrap" bower package.
  community.general.bower:
    name: bootstrap

- name: Install "bootstrap" bower package on version 3.1.1.
  community.general.bower:
    name: bootstrap
    version: '3.1.1'

- name: Remove the "bootstrap" bower package.
  community.general.bower:
    name: bootstrap
    state: absent

- name: Install packages based on bower.json.
  community.general.bower:
    path: /app/location

- name: Update packages based on bower.json to their latest version.
  community.general.bower:
    path: /app/location
    state: latest

# install bower locally and run from there
- npm:
    path: /app/location
    name: bower
    global: false
- community.general.bower:
    path: /app/location
    relative_execpath: node_modules/.bin

