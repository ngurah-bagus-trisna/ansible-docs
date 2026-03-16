> MODULE [1mcommunity.general.slackpkg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/slackpkg.py)

  Manage binary packages for Slackware using `slackpkg' which is
  available in versions after 12.2.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Name of package to install/remove.
        aliases: [pkg]
        elements: str
        type: list

   state   State of the package, you can use `installed' as an alias
           for `present' and `removed' as one for `absent'.
        choices: [present, absent, latest, installed, removed]
        default: present
        type: str

   update_cache  Update the package database first.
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

[1mREQUIREMENTS:[0m  Slackware >= 12.2


[1mAUTHOR[0m: Kim Nørgaard (@KimNorgaard)

[1mEXAMPLES:[0m
- name: Install package foo
  community.general.slackpkg:
    name: foo
    state: present

- name: Remove packages foo and bar
  community.general.slackpkg:
    name: foo,bar
    state: absent

- name: Make sure that it is the most updated package
  community.general.slackpkg:
    name: foo
    state: latest

