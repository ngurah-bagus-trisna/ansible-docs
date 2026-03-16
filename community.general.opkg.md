> MODULE [1mcommunity.general.opkg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/opkg.py)

  Manages ipk packages for OpenWrt and Openembedded/Yocto based Linux
  distributions.

[1mOPTIONS[0m (red indicates it is required):

   executable  The executable location for `opkg'.
        default: null
        type: path

   force   The `opkg --force' parameter used.
           State `""' is deprecated and will be removed in
           community.general 12.0.0. Please omit the parameter `force'
           to obtain the same behavior.
        choices: ['', depends, maintainer, reinstall, overwrite, downgrade, space, postinstall, remove,
          checksum, removal-of-dependent-packages]
        default: null
        type: str

   [1mname[0m    Name of package(s) to install/remove.
           `NAME=VERSION' syntax is also supported to install a
           package in a certain version. See the examples. This only
           works on Yocto based Linux distributions (opkg>=0.3.2) and
           not for OpenWrt. This is supported since community.general
           6.2.0.
        aliases: [pkg]
        elements: str
        type: list

   state   State of the package.
        choices: [present, absent, installed, removed]
        default: present
        type: str

   update_cache  Update the package DB first.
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

[1mREQUIREMENTS:[0m  opkg, python


[1mAUTHOR[0m: Patrick Pelletier (@skinp)

[1mEXAMPLES:[0m
- name: Install foo
  community.general.opkg:
    name: foo
    state: present

- name: Install foo in version 1.2 (opkg>=0.3.2 on Yocto based Linux distributions)
  community.general.opkg:
    name: foo=1.2
    state: present

- name: Update cache and install foo
  community.general.opkg:
    name: foo
    state: present
    update_cache: true

- name: Remove foo
  community.general.opkg:
    name: foo
    state: absent

- name: Remove foo and bar
  community.general.opkg:
    name:
      - foo
      - bar
    state: absent

- name: Install foo using overwrite option forcibly
  community.general.opkg:
    name: foo
    state: present
    force: overwrite

[1mRETURN VALUES:[0m

   version  Version of opkg.
        returned: always
        sample: 2.80.0
        type: str

