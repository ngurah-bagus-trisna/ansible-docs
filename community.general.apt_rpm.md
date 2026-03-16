> MODULE [1mcommunity.general.apt_rpm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/apt_rpm.py)

  Manages packages with `apt-rpm'. Both low-level (`rpm') and
  high-level (`apt-get') package manager binaries required.

[1mOPTIONS[0m (red indicates it is required):

   clean   Run the equivalent of `apt-get clean' to clear out the
           local repository of retrieved package files. It removes
           everything but the lock file from
           `/var/cache/apt/archives/' and
           `/var/cache/apt/archives/partial/'.
           Can be run as part of the package installation (clean runs
           before install) or as a separate step.
        default: false
        type: bool

   dist_upgrade  If true performs an `apt-get dist-upgrade' to upgrade
                 system.
        default: false
        type: bool

   package  List of packages to install, upgrade, or remove.
            Since community.general 8.0.0, may include paths to local
            `.rpm' files if `state=installed' or `state=present',
            requires `rpm' Python module.
        aliases: [name, pkg]
        default: null
        elements: str
        type: list

   state   Indicates the desired package state.
           Please note that `present' and `installed' are equivalent
           to `latest' right now. This will change in the future. To
           simply ensure that a package is installed, without
           upgrading it, use the `present_not_latest' state.
           The states `latest' and `present_not_latest' have been
           added in community.general 8.6.0.
        choices: [absent, present, present_not_latest, installed, removed, latest]
        default: present
        type: str

   update_cache  Run the equivalent of `apt-get update' before the
                 operation. Can be run as part of the package
                 installation or as a separate step.
                 Default is not to update the cache.
        default: false
        type: bool

   update_kernel  If true performs an `update-kernel' to upgrade
                  kernel packages.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  `rpm' Python package (rpm bindings), optional.
        Required if `package' option includes local
        files.


[1mAUTHOR[0m: Evgenii Terechkov (@evgkrsk)

[1mEXAMPLES:[0m
- name: Install package foo
  community.general.apt_rpm:
    pkg: foo
    state: present

- name: Install packages foo and bar
  community.general.apt_rpm:
    pkg:
      - foo
      - bar
    state: present

- name: Remove package foo
  community.general.apt_rpm:
    pkg: foo
    state: absent

- name: Remove packages foo and bar
  community.general.apt_rpm:
    pkg: foo,bar
    state: absent

# bar will be the updated if a newer version exists
- name: Update the package database and install bar
  community.general.apt_rpm:
    name: bar
    state: present
    update_cache: true

- name: Run the equivalent of "apt-get clean" as a separate step
  community.general.apt_rpm:
    clean: true

- name: Perform cache update and complete system upgrade (includes kernel)
  community.general.apt_rpm:
    update_cache: true
    dist_upgrade: true
    update_kernel: true

