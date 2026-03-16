> MODULE [1mcommunity.general.npm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/npm.py)

  Manage node.js packages with Node Package Manager (npm).

[1mOPTIONS[0m (red indicates it is required):

   ci      Install packages based on package-lock file, same as
           running `npm ci'.
        default: false
        type: bool

   executable  The executable location for npm.
               This is useful if you are using a version manager, such
               as nvm.
        default: null
        type: path

   force   Use the `--force' flag when installing.
        default: false
        type: bool

   global  Install the node.js library globally.
        default: false
        type: bool

   ignore_scripts  Use the `--ignore-scripts' flag when installing.
        default: false
        type: bool

   name    The name of a node.js library to install.
        default: null
        type: str

   no_bin_links  Use the `--no-bin-links' flag when installing.
        default: false
        type: bool

   no_optional  Use the `--no-optional' flag when installing.
        default: false
        type: bool

   path    The base path where to install the node.js libraries.
        default: null
        type: path

   production  Install dependencies in production mode, excluding
               devDependencies.
        default: false
        type: bool

   registry  The registry to install modules from.
        default: null
        type: str

   state   The state of the node.js library.
        choices: [present, absent, latest]
        default: present
        type: str

   unsafe_perm  Use the `--unsafe-perm' flag when installing.
        default: false
        type: bool

   version  The version to be installed.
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

[1mREQUIREMENTS:[0m  npm installed in bin path (recommended
        /usr/local/bin)


[1mAUTHOR[0m: Chris Hoffman (@chrishoffman)

[1mEXAMPLES:[0m
- name: Install "coffee-script" node.js package.
  community.general.npm:
    name: coffee-script
    path: /app/location

- name: Install "coffee-script" node.js package on version 1.6.1.
  community.general.npm:
    name: coffee-script
    version: '1.6.1'
    path: /app/location

- name: Install "coffee-script" node.js package globally.
  community.general.npm:
    name: coffee-script
    global: true

- name: Force Install "coffee-script" node.js package.
  community.general.npm:
    name: coffee-script
    force: true

- name: Remove the globally package "coffee-script".
  community.general.npm:
    name: coffee-script
    global: true
    state: absent

- name: Install "coffee-script" node.js package from custom registry.
  community.general.npm:
    name: coffee-script
    registry: 'http://registry.mysite.com'

- name: Install packages based on package.json.
  community.general.npm:
    path: /app/location

- name: Update packages based on package.json to their latest version.
  community.general.npm:
    path: /app/location
    state: latest

- name: Install packages based on package.json using the npm installed with nvm v0.10.1.
  community.general.npm:
    path: /app/location
    executable: /opt/nvm/v0.10.1/bin/npm
    state: present

