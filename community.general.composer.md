> MODULE [1mcommunity.general.composer[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/composer.py)

  Composer is a tool for dependency management in PHP. It allows you
  to declare the dependent libraries your project needs and it will
  install them in your project for you.

[1mOPTIONS[0m (red indicates it is required):

   apcu_autoloader  Uses APCu to cache found/not-found classes.
        default: false
        type: bool

   arguments  Composer arguments like required package, version and so
              on.
        default: ''
        type: str

   classmap_authoritative  Autoload classes from classmap only.
                           Implicitly enable optimize_autoloader.
                           Recommended especially for production, but
                           can take a bit of time to run.
        default: false
        type: bool

   command  Composer command like `install', `update' and so on.
        default: install
        type: str

   composer_executable  Path to composer executable on the remote
                        host, if composer is not in `PATH' or a custom
                        composer is needed.
        default: null
        type: path

   executable  Path to PHP executable on the remote host, if PHP is
               not in `PATH'.
        aliases: [php_path]
        default: null
        type: path

   global_command  Runs the specified command globally.
        default: false
        type: bool

   ignore_platform_reqs  Ignore php, hhvm, lib-* and ext-*
                         requirements and force the installation even
                         if the local machine does not fulfill these.
        default: false
        type: bool

   no_dev  Disables installation of require-dev packages (see
           `--no-dev').
        default: true
        type: bool

   no_plugins  Disables all plugins (see `--no-plugins').
        default: false
        type: bool

   no_scripts  Skips the execution of all scripts defined in
               composer.json (see `--no-scripts').
        default: false
        type: bool

   optimize_autoloader  Optimize autoloader during autoloader dump
                        (see `--optimize-autoloader').
                        Convert PSR-0/4 autoloading to classmap to get
                        a faster autoloader.
                        Recommended especially for production, but can
                        take a bit of time to run.
        default: true
        type: bool

   prefer_dist  Forces installation from package dist even for dev
                versions (see `--prefer-dist').
        default: false
        type: bool

   prefer_source  Forces installation from package sources when
                  possible (see `--prefer-source').
        default: false
        type: bool

   working_dir  Directory of your project (see `--working-dir'). This
                is required when the command is not run globally.
                Will be ignored if `global_command=true'.
        default: null
        type: path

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
      * Default options that are always appended in each
        execution are `--no-ansi', `--no-interaction' and
        `--no-progress' if available.
      * We received reports about issues on macOS if composer
        was installed by Homebrew. Please use the official
        install method to avoid issues.

[1mREQUIREMENTS:[0m  php, composer installed in bin path (recommended
        `/usr/local/bin') or specified in
        `composer_executable'


[1mAUTHOR[0m: Dimitrios Tydeas Mengidis (@dmtrs), René Moser (@resmo)

[1mEXAMPLES:[0m
- name: Download and installs all libs and dependencies outlined in the /path/to/project/composer.lock
  community.general.composer:
    command: install
    working_dir: /path/to/project

- name: Install a new package
  community.general.composer:
    command: require
    arguments: my/package
    working_dir: /path/to/project

- name: Clone and install a project with all dependencies
  community.general.composer:
    command: create-project
    arguments: package/package /path/to/project ~1.0
    working_dir: /path/to/project
    prefer_dist: true

- name: Install a package globally
  community.general.composer:
    command: require
    global_command: true
    arguments: my/package

