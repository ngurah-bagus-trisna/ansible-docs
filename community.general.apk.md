> MODULE [1mcommunity.general.apk[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/apk.py)

  Manages `apk' packages for Alpine Linux.

[1mOPTIONS[0m (red indicates it is required):

   available  During upgrade, reset versioned world dependencies and
              change logic to prefer replacing or downgrading packages
              (instead of holding them) if the currently installed
              package is no longer available from any repository.
        default: false
        type: bool

   name    A package name, like `foo', or multiple packages, like
           `foo,bar'.
           Do not include additional whitespace when specifying
           multiple packages as a string. Prefer YAML lists over
           comma-separating multiple package names.
        default: null
        elements: str
        type: list

   no_cache  Do not use any local cache path.
        default: false
        type: bool

   repository  A package repository or multiple repositories. Unlike
               with the underlying apk command, this list will
               override the system repositories rather than supplement
               them.
        default: null
        elements: str
        type: list

   state   Indicates the desired package(s) state.
           `present' ensures the package(s) is/are present.
           `installed' can be used as an alias.
           `absent' ensures the package(s) is/are absent. `removed'
           can be used as an alias.
           `latest' ensures the package(s) is/are present and the
           latest version(s).
        choices: [present, absent, latest, installed, removed]
        default: present
        type: str

   update_cache  Update repository indexes. Can be run with other
                 steps or on its own.
        default: false
        type: bool

   upgrade  Upgrade all installed packages to their latest version.
        default: false
        type: bool

   world   Use a custom world file when checking for explicitly
           installed packages. The file is used only when a value is
           provided for `name', and `state' is set to `present' or
           `latest'.
        default: /etc/apk/world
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

[1mNOTES:[0m
      * `name' and `upgrade' are mutually exclusive.
      * When used with a `loop:' each package will be processed
        individually, it is much more efficient to pass the list
        directly to the `name' option.

[1mAUTHOR[0m: Kevin Brebanov (@kbrebanov)

[1mEXAMPLES:[0m
- name: Update repositories and install foo package
  community.general.apk:
    name: foo
    update_cache: true

- name: Update repositories and install foo and bar packages
  community.general.apk:
    name: foo,bar
    update_cache: true

- name: Remove foo package
  community.general.apk:
    name: foo
    state: absent

- name: Remove foo and bar packages
  community.general.apk:
    name: foo,bar
    state: absent

- name: Install the package foo
  community.general.apk:
    name: foo
    state: present

- name: Install the packages foo and bar
  community.general.apk:
    name: foo,bar
    state: present

- name: Update repositories and update package foo to latest version
  community.general.apk:
    name: foo
    state: latest
    update_cache: true

- name: Update repositories and update packages foo and bar to latest versions
  community.general.apk:
    name: foo,bar
    state: latest
    update_cache: true

- name: Update all installed packages to the latest versions
  community.general.apk:
    upgrade: true

- name: Upgrade / replace / downgrade / uninstall all installed packages to the latest versions available
  community.general.apk:
    available: true
    upgrade: true

- name: Update repositories as a separate step
  community.general.apk:
    update_cache: true

- name: Install package from a specific repository
  community.general.apk:
    name: foo
    state: latest
    update_cache: true
    repository: http://dl-3.alpinelinux.org/alpine/edge/main

- name: Install package without using cache
  community.general.apk:
    name: foo
    state: latest
    no_cache: true

- name: Install package checking a custom world
  community.general.apk:
    name: foo
    state: latest
    world: /etc/apk/world.custom

[1mRETURN VALUES:[0m

   packages  A list of packages that have been changed.
        returned: when packages have changed
        sample: [package, other-package]
        type: list

