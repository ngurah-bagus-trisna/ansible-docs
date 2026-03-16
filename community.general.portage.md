> MODULE [1mcommunity.general.portage[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/portage.py)

  Manages Gentoo packages.

[1mOPTIONS[0m (red indicates it is required):

   backtrack  Set backtrack value (`--backtrack').
        default: null
        type: int

   changed_use  Include installed packages where USE flags have
                changed, except when.
                Flags that the user has not enabled are added or
                removed.
                (`--changed-use').
        default: false
        type: bool

   deep    Consider the entire dependency tree of packages (`--deep').
        default: false
        type: bool

   depclean  Remove packages not needed by explicitly merged packages
             (`--depclean').
             If no package is specified, clean up the world's
             dependencies.
             Otherwise, `--depclean' serves as a dependency aware
             version of `--unmerge'.
        default: false
        type: bool

   getbinpkg  Prefer packages specified at `PORTAGE_BINHOST' in
              `make.conf'.
        default: false
        type: bool

   getbinpkgonly  Merge only packages specified at `PORTAGE_BINHOST'
                  in `make.conf'.
        default: false
        type: bool

   jobs    Specifies the number of packages to build simultaneously.
           Since version 2.6: Value of `0' or `false' resets any
           previously added `--jobs' setting values.
        default: null
        type: int

   keepgoing  Continue as much as possible after an error.
        default: false
        type: bool

   loadavg  Specifies that no new builds should be started if there
            are other builds running and the load average is at least
            LOAD.
            Since version 2.6: Value of 0 or False resets any
            previously added `--load-average' setting values.
        default: null
        type: float

   newuse  Include installed packages where USE flags have changed
           (`--newuse').
        default: false
        type: bool

   nodeps  Only merge packages but not their dependencies
           (`--nodeps').
        default: false
        type: bool

   noreplace  Do not re-emerge installed packages (`--noreplace').
        default: true
        type: bool

   oneshot  Do not add the packages to the world file (`--oneshot').
        default: false
        type: bool

   onlydeps  Only merge packages' dependencies but not the packages
             (`--onlydeps').
        default: false
        type: bool

   package  Package atom or set, for example `sys-apps/foo' or
            `>foo-2.13' or `@world'.
        aliases: [name]
        default: null
        elements: str
        type: list

   quiet   Run emerge in quiet mode (`--quiet').
        default: false
        type: bool

   quietbuild  Redirect all build output to logs alone, and do not
               display it on stdout (`--quiet-build').
        default: false
        type: bool

   quietfail  Suppresses display of the build log on stdout
              (--quiet-fail).
              Only the die message and the path of the build log will
              be displayed on stdout.
        default: false
        type: bool

   select  If set to `true', explicitely add the package to the world
           file.
           Please note that this option is not used for idempotency,
           it is only used when actually installing a package.
        default: null
        type: bool

   state   State of the package atom.
        choices: [present, installed, emerged, absent, removed, unmerged, latest]
        default: present
        type: str

   sync    Sync package repositories first.
           If `yes', perform `emerge --sync'.
           If `web', perform `emerge-webrsync'.
        choices: [web, 'yes', 'no']
        default: null
        type: str

   update  Update packages to the best version available (`--update').
        default: false
        type: bool

   usepkg  Tries to use the binary package(s) in the locally available
           packages directory.
        default: false
        type: bool

   usepkgonly  Merge only binaries (no compiling).
        default: false
        type: bool

   verbose  Run emerge in verbose mode (`--verbose').
        default: false
        type: bool

   withbdeps  Specifies that build time dependencies should be
              installed.
        default: null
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

[1mAUTHOR[0m: William L Thomson Jr (@wltjr), Yap Sok Ann (@sayap), Andrew Udvare (@Tatsh)

[1mEXAMPLES:[0m
- name: Make sure package foo is installed
  community.general.portage:
    package: foo
    state: present

- name: Make sure package foo is not installed
  community.general.portage:
    package: foo
    state: absent

- name: Update package foo to the latest version (os specific alternative to latest)
  community.general.portage:
    package: foo
    update: true

- name: Install package foo using PORTAGE_BINHOST setup
  community.general.portage:
    package: foo
    getbinpkg: true

- name: Re-install world from binary packages only and do not allow any compiling
  community.general.portage:
    package: '@world'
    usepkgonly: true

- name: Sync repositories and update world
  community.general.portage:
    package: '@world'
    update: true
    deep: true
    sync: true

- name: Remove unneeded packages
  community.general.portage:
    depclean: true

- name: Remove package foo if it is not explicitly needed
  community.general.portage:
    package: foo
    state: absent
    depclean: true

