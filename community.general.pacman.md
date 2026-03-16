> MODULE [1mcommunity.general.pacman[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pacman.py)

  Manage packages with the [4mpacman[0m package manager, which is
  used by Arch Linux and its variants.

[1mOPTIONS[0m (red indicates it is required):

   executable  Path of the binary to use. This can either be `pacman'
               or a pacman compatible AUR helper.
               Pacman compatibility is unfortunately ill defined, in
               particular, this modules makes extensive use of the
               `--print-format' directive which is known not to be
               implemented by some AUR helpers (notably, `yay').
               Beware that AUR helpers might behave unexpectedly and
               are therefore not recommended.
        default: pacman
        type: str

   extra_args  Additional option to pass to pacman when enforcing
               `state'.
        default: ''
        type: str

   force   When removing packages, forcefully remove them, without any
           checks. Same as `extra_args="--nodeps --nodeps"'.
           When combined with `update_cache', force a refresh of all
           package databases. Same as
           `update_cache_extra_args="--refresh --refresh"'.
        default: false
        type: bool

   name    Name or list of names of the package(s) or file(s) to
           install, upgrade, or remove. Cannot be used in combination
           with `upgrade'.
        aliases: [package, pkg]
        default: null
        elements: str
        type: list

   reason  The install reason to set for the packages.
        choices: [dependency, explicit]
        default: null
        type: str

   reason_for  Set the install reason for `all' packages or only for
               `new' packages.
               In case of `state=latest' already installed packages
               which will be updated to a newer version are not
               counted as `new'.
        choices: [all, new]
        default: new
        type: str

   remove_nosave  When removing packages, do not save modified
                  configuration files as `.pacsave' files. (passes
                  `--nosave' to pacman).
        default: false
        type: bool

   state   Whether to install (`present' or `installed', `latest'), or
           remove (`absent' or `removed') a package.
           `present' and `installed' will simply ensure that a desired
           package is installed.
           `latest' will update the specified package if it is not of
           the latest available version.
           `absent' and `removed' will remove the specified package.
        choices: [absent, installed, latest, present, removed]
        default: present
        type: str

   update_cache  Whether or not to refresh the master package lists.
                 This can be run as part of a package installation or
                 as a separate step.
                 If not specified, it defaults to `false'.
                 Please note that this option only had an influence on
                 the module's `changed' state if `name' and `upgrade'
                 are not specified before community.general 5.0.0. See
                 the examples for how to keep the old behavior.
        default: null
        type: bool

   update_cache_extra_args  Additional option to pass to pacman when
                            enforcing `update_cache'.
        default: ''
        type: str

   upgrade  Whether or not to upgrade the whole system. Cannot be used
            in combination with `name'.
            If not specified, it defaults to `false'.
        default: null
        type: bool

   upgrade_extra_args  Additional option to pass to pacman when
                       enforcing `upgrade'.
        default: ''
        type: str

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
      * When used with a `loop:' each package will be processed
        individually, it is much more efficient to pass the list
        directly to the `name' option.
      * To use an AUR helper (`executable' option), a few extra
        setup steps might be required beforehand. For example, a
        dedicated build user with permissions to install
        packages could be necessary.
      * In the tests, while using `yay' as the `executable'
        option, the module failed to install AUR packages with
        the error: `error: target not found: <pkg>'.

[1mAUTHOR[0m: Indrajit Raychaudhuri (@indrajitr), Aaron Bull Schaefer (@elasticdog) <aaron@elasticdog.com>, Maxime de Roucy (@tchernomax), Jean Raby (@jraby)

[1mEXAMPLES:[0m
- name: Install package foo from repo
  community.general.pacman:
    name: foo
    state: present

- name: Install package bar from file
  community.general.pacman:
    name: ~/bar-1.0-1-any.pkg.tar.xz
    state: present

- name: Install package foo from repo and bar from file
  community.general.pacman:
    name:
      - foo
      - ~/bar-1.0-1-any.pkg.tar.xz
    state: present

- name: Install package from AUR using a Pacman compatible AUR helper
  community.general.pacman:
    name: foo
    state: present
    executable: yay
    extra_args: --builddir /var/cache/yay

- name: Upgrade package foo
  # The 'changed' state of this call will indicate whether the cache was
  # updated *or* whether foo was installed/upgraded.
  community.general.pacman:
    name: foo
    state: latest
    update_cache: true

- name: Remove packages foo and bar
  community.general.pacman:
    name:
      - foo
      - bar
    state: absent

- name: Recursively remove package baz
  community.general.pacman:
    name: baz
    state: absent
    extra_args: --recursive

- name: Run the equivalent of "pacman -Sy" as a separate step
  community.general.pacman:
    update_cache: true

- name: Run the equivalent of "pacman -Su" as a separate step
  community.general.pacman:
    upgrade: true

- name: Run the equivalent of "pacman -Syu" as a separate step
  # Since community.general 5.0.0 the 'changed' state of this call
  # will be 'true' in case the cache was updated, or when a package
  # was updated.
  #
  # The previous behavior was to only indicate whether something was
  # upgraded. To keep the old behavior, add the following to the task:
  #
  #   register: result
  #   changed_when: result.packages | length > 0
  community.general.pacman:
    update_cache: true
    upgrade: true

- name: Run the equivalent of "pacman -Rdd", force remove package baz
  community.general.pacman:
    name: baz
    state: absent
    force: true

- name: Install foo as dependency and leave reason untouched if already installed
  community.general.pacman:
    name: foo
    state: present
    reason: dependency
    reason_for: new

- name: Run the equivalent of "pacman -S --asexplicit", mark foo as explicit and install it if not present
  community.general.pacman:
    name: foo
    state: present
    reason: explicit
    reason_for: all

[1mRETURN VALUES:[0m

   cache_updated  The changed status of `pacman -Sy'.
                  Useful when `name' or `upgrade=true' are specified
                  next to `update_cache=true'.
        returned: success, when `update_cache=true'
        sample: false
        type: bool

   packages  A list of packages that have been changed.
             Before community.general 4.5.0 this was only returned
             when `upgrade=true'. In community.general 4.5.0, it was
             sometimes omitted when the package list is empty, but
             since community.general 4.6.0 it is always returned when
             `name' is specified or `upgrade=true'.
        elements: str
        returned: success and `name' is specified or `upgrade=true'
        sample: [package, other-package]
        type: list

   stderr  Error output from pacman.
        returned: success, when needed
        sample: 'warning: libtool: local (2.4.6+44+gb9b44533-14) is newer than core (2.4.6+42+gb88cebd5-15)
        
          warning ...'
        type: str

   stdout  Output from pacman.
        returned: success, when needed
        sample: ':: Synchronizing package databases...  core is up to date :: Starting full
          system upgrade...'
        type: str

