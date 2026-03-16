> MODULE [1mcommunity.general.bundler[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bundler.py)

  Manage installation and Gem version dependencies for Ruby using the
  Bundler gem.

[1mOPTIONS[0m (red indicates it is required):

   binstub_directory  Only applies if `state=present'. Specifies the
                      directory to install any gem bins files to. When
                      executed the bin files will run within the
                      context of the Gemfile and fail if any required
                      gem dependencies are not installed. If `chdir'
                      is set then this path is relative to `chdir'.
        default: null
        type: path

   chdir   The directory to execute the bundler commands from. This
           directory needs to contain a valid Gemfile or .bundle/
           directory.
           If not specified, it will default to the temporary working
           directory.
        default: null
        type: path

   clean   Only applies if `state=present'. If set removes any gems on
           the target host that are not in the gemfile.
        default: false
        type: bool

   deployment_mode  Only applies if `state=present'. If set it will
                    install gems in `./vendor/bundle' instead of the
                    default location. Requires a `Gemfile.lock' file
                    to have been created prior.
        default: false
        type: bool

   exclude_groups  A list of Gemfile groups to exclude during
                   operations. This only applies when `state=present'.
                   Bundler considers this a 'remembered' property for
                   the Gemfile and will automatically exclude groups
                   in future operations even if `exclude_groups' is
                   not set.
        default: null
        elements: str
        type: list

   executable  The path to the bundler executable.
        default: null
        type: str

   extra_args  A space separated string of additional commands that
               can be applied to the Bundler command. Refer to the
               Bundler documentation for more information.
        default: null
        type: str

   gem_path  Only applies if `state=present'. Specifies the directory
             to install the gems into. If `chdir' is set then this
             path is relative to `chdir'.
             If not specified the default RubyGems gem paths will be
             used.
        default: null
        type: path

   gemfile  Only applies if `state=present'. The path to the gemfile
            to use to install gems.
            If not specified it will default to the Gemfile in current
            directory.
        default: null
        type: path

   local   If set only installs gems from the cache on the target
           host.
        default: false
        type: bool

   state   The desired state of the Gem bundle. `latest' updates gems
           to the most recent, acceptable version.
        choices: [present, latest]
        default: present
        type: str

   user_install  Only applies if `state=present'. Installs gems in the
                 local user's cache or for all users.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Tim Hoiberg (@thoiberg)

[1mEXAMPLES:[0m
- name: Install gems from a Gemfile in the current directory
  community.general.bundler:
    state: present
    executable: ~/.rvm/gems/2.1.5/bin/bundle

- name: Exclude the production group from installing
  community.general.bundler:
    state: present
    exclude_groups: production

- name: Install gems into ./vendor/bundle
  community.general.bundler:
    state: present
    deployment_mode: true

- name: Install gems using a Gemfile in another directory
  community.general.bundler:
    state: present
    gemfile: ../rails_project/Gemfile

- name: Update Gemfile in another directory
  community.general.bundler:
    state: latest
    chdir: ~/rails_project

