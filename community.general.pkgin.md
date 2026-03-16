> MODULE [1mcommunity.general.pkgin[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pkgin.py)

  The standard package manager for SmartOS, but also usable on NetBSD
  or any OS that uses `pkgsrc'. (Home: http://pkgin.net/).

[1mOPTIONS[0m (red indicates it is required):

   clean   Clean packages cache.
        default: false
        type: bool

   force   Force package reinstall.
        default: false
        type: bool

   full_upgrade  Upgrade all packages to their newer versions.
        default: false
        type: bool

   name    Name of package to install/remove;
           Multiple names may be given, separated by commas.
        aliases: [pkg]
        default: null
        elements: str
        type: list

   state   Intended state of the package.
        choices: [present, absent]
        default: present
        type: str

   update_cache  Update repository database. Can be run with other
                 steps or on its own.
        default: false
        type: bool

   upgrade  Upgrade main packages to their newer versions.
        default: false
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

[1mNOTES:[0m
      * Known bug with pkgin < 0.8.0: if a package is removed
        and another package depends on it, the other package
        will be silently removed as well.

[1mAUTHOR[0m: Larry Gilbert (@L2G), Shaun Zinck (@szinck), Jasper Lievisse Adriaanse (@jasperla)

[1mEXAMPLES:[0m
- name: Install package foo
  community.general.pkgin:
    name: foo
    state: present

- name: Install specific version of foo package
  community.general.pkgin:
    name: foo-2.0.1
    state: present

- name: Update cache and install foo package
  community.general.pkgin:
    name: foo
    update_cache: true

- name: Remove package foo
  community.general.pkgin:
    name: foo
    state: absent

- name: Remove packages foo and bar
  community.general.pkgin:
    name: foo,bar
    state: absent

- name: Update repositories as a separate step
  community.general.pkgin:
    update_cache: true

- name: Upgrade main packages (equivalent to pkgin upgrade)
  community.general.pkgin:
    upgrade: true

- name: Upgrade all packages (equivalent to pkgin full-upgrade)
  community.general.pkgin:
    full_upgrade: true

- name: Force-upgrade all packages (equivalent to pkgin -F full-upgrade)
  community.general.pkgin:
    full_upgrade: true
    force: true

- name: Clean packages cache (equivalent to pkgin clean)
  community.general.pkgin:
    clean: true

