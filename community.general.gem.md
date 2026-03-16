> MODULE [1mcommunity.general.gem[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gem.py)

  Manage installation and uninstallation of Ruby gems.

[1mOPTIONS[0m (red indicates it is required):

   bindir  Install executables into a specific directory.
        default: null
        type: path

   build_flags  Allow adding build flags for gem compilation.
        default: null
        type: str

   env_shebang  Rewrite the shebang line on installed scripts to use
                /usr/bin/env.
        default: false
        type: bool

   executable  Override the path to the gem executable.
        default: null
        type: path

   force   Force gem to (un-)install, bypassing dependency checks.
        default: false
        type: bool

   gem_source  The path to a local gem used as installation source.
        default: null
        type: path

   include_dependencies  Whether to include dependencies or not.
        default: true
        type: bool

   include_doc  Install with or without docs.
        default: false
        type: bool

   install_dir  Install the gems into a specific directory. These gems
                will be independent from the global installed ones.
                Specifying this requires user_install to be false.
        default: null
        type: path

   [1mname[0m    The name of the gem to be managed.
        type: str

   norc    Avoid loading any `.gemrc' file. Ignored for RubyGems prior
           to 2.5.2.
           The default changed from `false' to `true' in
           community.general 6.0.0.
        default: true
        type: bool

   pre_release  Allow installation of pre-release versions of the gem.
        default: false
        type: bool

   repository  The repository from which the gem will be installed.
        aliases: [source]
        default: null
        type: str

   state   The desired state of the gem. `latest' ensures that the
           latest version is installed.
        choices: [present, absent, latest]
        default: present
        type: str

   user_install  Install gem in user's local gems cache or for all
                 users.
        default: true
        type: bool

   version  Version of the gem to be installed/removed.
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

[1mAUTHOR[0m: Ansible Core Team, Johan Wiren (@johanwiren)

[1mEXAMPLES:[0m
- name: Install version 1.0 of vagrant
  community.general.gem:
    name: vagrant
    version: 1.0
    state: present

- name: Install latest available version of rake
  community.general.gem:
    name: rake
    state: latest

- name: Install rake version 1.0 from a local gem on disk
  community.general.gem:
    name: rake
    gem_source: /path/to/gems/rake-1.0.gem
    state: present

