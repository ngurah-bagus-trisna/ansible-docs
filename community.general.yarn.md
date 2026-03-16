> MODULE [1mcommunity.general.yarn[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/yarn.py)

  Manage Node.js packages with the Yarn package manager
  https://yarnpkg.com/.

[1mOPTIONS[0m (red indicates it is required):

   executable  The executable location for yarn.
        default: null
        type: path

   global  Install the Node.js library globally.
        default: false
        type: bool

   ignore_scripts  Use the `--ignore-scripts' flag when installing.
        default: false
        type: bool

   name    The name of a Node.js library to install.
           If omitted all packages in package.json are installed.
           To globally install from local Node.js library. Prepend
           `file:' to the path of the Node.js library.
        default: null
        type: str

   path    The base path where Node.js installs libraries.
           This is where the `node_modules' folder lives.
        default: null
        type: path

   production  Install dependencies in production mode.
               `yarn' ignores any dependencies under devDependencies
               in `package.json'.
        default: false
        type: bool

   registry  The registry to install modules from.
        default: null
        type: str

   state   Installation state of the named Node.js library.
           If `absent' is selected, a `name' option must be provided.
        choices: [present, absent, latest]
        default: present
        type: str

   version  The version of the library to be installed.
            Must be in semver format. If "latest" is desired, use
            `state' arg instead.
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

[1mREQUIREMENTS:[0m  Yarn installed in bin path (typically
        `/usr/local/bin')


[1mAUTHOR[0m: David Gunter (@verkaufer), Chris Hoffman (@chrishoffman), creator of NPM Ansible module)

[1mEXAMPLES:[0m
- name: Install "imagemin" Node.js package.
  community.general.yarn:
    name: imagemin
    path: /app/location

- name: Install "imagemin" Node.js package on version 5.3.1
  community.general.yarn:
    name: imagemin
    version: '5.3.1'
    path: /app/location

- name: Install "imagemin" Node.js package globally.
  community.general.yarn:
    name: imagemin
    global: true

- name: Remove the globally-installed package "imagemin".
  community.general.yarn:
    name: imagemin
    global: true
    state: absent

- name: Install "imagemin" Node.js package from custom registry.
  community.general.yarn:
    name: imagemin
    registry: 'http://registry.mysite.com'

- name: Install packages based on package.json.
  community.general.yarn:
    path: /app/location

- name: Update all packages in package.json to their latest version.
  community.general.yarn:
    path: /app/location
    state: latest

[1mRETURN VALUES:[0m

   out     Output generated from Yarn.
        returned: always
        sample: yarn add v0.16.1[1/4] Resolving packages...[2/4] Fetching packages...[3/4]
          Linking dependencies...[4/4] Building fresh packages...success Saved lockfile.success
          Saved 1 new dependency..left-pad@1.1.3 Done in 0.59s.
        type: str

