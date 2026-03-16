> MODULE [1mcommunity.general.locale_gen[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/locale_gen.py)

  Manages locales in Debian and Ubuntu systems.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Name and encoding of the locales, such as `en_GB.UTF-8'.
           Before community.general 9.3.0, this was a string. Using a
           string still works.
        elements: str
        type: list

   state   Whether the locales shall be present.
        choices: [absent, present]
        default: present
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
      * If `/etc/locale.gen' exists, the module will assume to
        be using the [1mglibc[0m mechanism, else if
        `/var/lib/locales/supported.d/' exists it will assume to
        be using the [1mubuntu_legacy[0m mechanism, else it
        will raise an error.
      * When using glibc mechanism, it will manage locales by
        editing `/etc/locale.gen' and running `locale-gen'.
      * When using ubuntu_legacy mechanism, it will manage
        locales by editing `/var/lib/locales/supported.d/local'
        and then running `locale-gen'.
      * Please note that the code path that uses ubuntu_legacy
        mechanism has not been tested for a while, because
        Ubuntu is already using the glibc mechanism. There is no
        support for that, given our inability to test it.
        Therefore, that mechanism is [1mdeprecated[0m and will
        be removed in community.general 13.0.0.
      * Currently the module is [1monly supported for Debian
        and Ubuntu[0m systems.
      * This module requires the package `locales' installed in
        Debian and Ubuntu systems.

[1mAUTHOR[0m: Augustus Kling (@AugustusKling)

[1mEXAMPLES:[0m
- name: Ensure a locale exists
  community.general.locale_gen:
    name: de_CH.UTF-8
    state: present

- name: Ensure multiple locales exist
  community.general.locale_gen:
    name:
      - en_GB.UTF-8
      - nl_NL.UTF-8
    state: present

[1mRETURN VALUES:[0m

   mechanism  Mechanism used to deploy the locales.
        choices: [glibc, ubuntu_legacy]
        returned: success
        sample: glibc
        type: str

