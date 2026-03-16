> MODULE [1mcommunity.general.pnpm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pnpm.py)

  Manage Node.js packages with the pnpm package manager
  <https://pnpm.io/>.

[1mOPTIONS[0m (red indicates it is required):

   alias   Alias of the Node.js library.
        default: null
        type: str

   dev     Install dependencies in development mode.
           Pnpm will ignore any regular dependencies in
           `package.json'.
        default: false
        type: bool

   executable  The executable location for pnpm.
               The default location it searches for is `PATH', fails
               if not set.
        default: null
        type: path

   global  Install the Node.js library globally.
        default: false
        type: bool

   ignore_scripts  Use the `--ignore-scripts' flag when installing.
        default: false
        type: bool

   name    The name of a Node.js library to install.
           All packages in `package.json' are installed if not
           provided.
        default: null
        type: str

   no_optional  Do not install optional packages, equivalent to
                `--no-optional'.
        default: false
        type: bool

   optional  Install dependencies in optional mode.
        default: false
        type: bool

   path    The base path to install the Node.js libraries.
        default: null
        type: path

   production  Install dependencies in production mode.
               Pnpm will ignore any dependencies under
               `devDependencies' in package.json.
        default: false
        type: bool

   state   Installation state of the named Node.js library.
           If `absent' is selected, a name option must be provided.
        choices: [present, absent, latest]
        default: present
        type: str

   version  The version of the library to be installed, in semver
            format.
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

[1mREQUIREMENTS:[0m  Pnpm executable present in `PATH'.


[1mAUTHOR[0m: Aritra Sen (@aretrosen), Chris Hoffman (@chrishoffman), creator of NPM Ansible module

[1mEXAMPLES:[0m
- name: Install "tailwindcss" Node.js package.
  community.general.pnpm:
    name: tailwindcss
    path: /app/location

- name: Install "tailwindcss" Node.js package on version 3.3.2
  community.general.pnpm:
    name: tailwindcss
    version: 3.3.2
    path: /app/location

- name: Install "tailwindcss" Node.js package globally.
  community.general.pnpm:
    name: tailwindcss
    global: true

- name: Install "tailwindcss" Node.js package as dev dependency.
  community.general.pnpm:
    name: tailwindcss
    path: /app/location
    dev: true

- name: Install "tailwindcss" Node.js package as optional dependency.
  community.general.pnpm:
    name: tailwindcss
    path: /app/location
    optional: true

- name: Install "tailwindcss" Node.js package version 0.1.3 as tailwind-1
  community.general.pnpm:
    name: tailwindcss
    alias: tailwind-1
    version: 0.1.3
    path: /app/location

- name: Remove the globally-installed package "tailwindcss".
  community.general.pnpm:
    name: tailwindcss
    global: true
    state: absent

- name: Install packages based on package.json.
  community.general.pnpm:
    path: /app/location

- name: Update all packages in package.json to their latest version.
  community.general.pnpm:
    path: /app/location
    state: latest

