> MODULE [1mcommunity.general.portinstall[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/portinstall.py)

  Manage packages for FreeBSD using `portinstall'.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Name of package to install/remove.
        aliases: [pkg]
        type: str

   state   State of the package.
        choices: [present, absent]
        default: present
        type: str

   use_packages  Use packages instead of ports whenever available.
        default: true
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

[1mAUTHOR[0m: berenddeboer (@berenddeboer)

[1mEXAMPLES:[0m
- name: Install package foo
  community.general.portinstall:
    name: foo
    state: present

- name: Install package security/cyrus-sasl2-saslauthd
  community.general.portinstall:
    name: security/cyrus-sasl2-saslauthd
    state: present

- name: Remove packages foo and bar
  community.general.portinstall:
    name: foo,bar
    state: absent

