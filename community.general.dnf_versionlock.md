> MODULE [1mcommunity.general.dnf_versionlock[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dnf_versionlock.py)

  Locks package versions using the `versionlock' plugin in `dnf' based
  systems. This plugin takes a set of name and versions for packages
  and excludes all other versions of those packages. This allows you
  to for example protect packages from being updated by newer
  versions. The state of the plugin that reflects locking of packages
  is the `locklist'.

[1mOPTIONS[0m (red indicates it is required):

   name    Package name spec to add or exclude to or delete from the
           `locklist' using the format expected by the `dnf repoquery'
           command.
           This parameter is mutually exclusive with `state=clean'.
        default: []
        elements: str
        type: list

   raw     Do not resolve package name specs to NEVRAs to find
           specific version to lock to. Instead the package name specs
           are used as they are. This enables locking to not yet
           available versions of the package.
        default: false
        type: bool

   state   Whether to add (`present' or `excluded') to or remove
           (`absent' or `clean') from the `locklist'.
           `present' will add a package name spec to the `locklist'.
           If there is a installed package that matches, then only
           that version will be added. Otherwise, all available
           package versions will be added.
           `excluded' will add a package name spec as excluded to the
           `locklist'. It means that packages represented by the
           package name spec will be excluded from transaction
           operations. All available package versions will be added.
           `absent' will delete entries in the `locklist' that match
           the package name spec.
           `clean' will delete all entries in the `locklist'. This
           option is mutually exclusive with `name'.
        choices: [absent, clean, excluded, present]
        default: present
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - The logics of the `versionlock' plugin for corner cases could be confusing, so
          please take in account that this module will do its best to give a `check_mode'
          prediction on what is going to happen. In case of doubt, check the documentation
          of the plugin.
        - Sometimes the module could predict changes in `check_mode' that will not be such
          because `versionlock' concludes that there is already a entry in `locklist' that
          already matches.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * In an ideal world, the `versionlock' plugin would have a
        dry-run option to know for sure what is going to happen.
        So far we have to work with a best guess as close as
        possible to the behaviour inferred from its code.
      * For most of cases where you want to lock and unlock
        specific versions of a package, this works fairly well.

[1mREQUIREMENTS:[0m  dnf, dnf-plugin-versionlock


[1mAUTHOR[0m: Roberto Moreda (@moreda) <moreda@allenta.com>

[1mEXAMPLES:[0m
- name: Prevent installed nginx from being updated
  community.general.dnf_versionlock:
    name: nginx
    state: present

- name: Prevent multiple packages from being updated
  community.general.dnf_versionlock:
    name:
      - nginx
      - haproxy
    state: present

- name: Remove lock from nginx to be updated again
  community.general.dnf_versionlock:
    package: nginx
    state: absent

- name: Exclude bind 32:9.11 from installs or updates
  community.general.dnf_versionlock:
    package: bind-32:9.11*
    state: excluded

- name: Keep bash package in major version 4
  community.general.dnf_versionlock:
    name: bash-0:4.*
    raw: true
    state: present

- name: Delete all entries in the locklist of versionlock
  community.general.dnf_versionlock:
    state: clean

[1mRETURN VALUES:[0m

   locklist_post  Locklist after module execution.
        elements: str
        returned: success and (not check mode or state is clean)
        sample: ['bash-0:4.4.20-1.el8_4.*']
        type: list

   locklist_pre  Locklist before module execution.
        elements: str
        returned: success
        sample: ['bash-0:4.4.20-1.el8_4.*', '!bind-32:9.11.26-4.el8_4.*']
        type: list

   specs_toadd  Package name specs meant to be added by versionlock.
        elements: str
        returned: success
        sample: [bash]
        type: list

   specs_todelete  Package name specs meant to be deleted by
                   versionlock.
        elements: str
        returned: success
        sample: [bind]
        type: list

