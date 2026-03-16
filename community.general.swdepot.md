> MODULE [1mcommunity.general.swdepot[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/swdepot.py)

  Will install, upgrade and remove packages with swdepot package
  manager (HP-UX).

[1mOPTIONS[0m (red indicates it is required):

   depot   The source repository from which install or upgrade a
           package.
        default: null
        type: str

   [1mname[0m    Package name.
        aliases: [pkg]
        type: str

   [1mstate[0m   Whether to install (`present', `latest'), or remove
           (`absent') a package.
        choices: [present, latest, absent]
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

[1mAUTHOR[0m: Raul Melo (@melodous)

[1mEXAMPLES:[0m
- name: Install a package
  community.general.swdepot:
    name: unzip-6.0
    state: present
    depot: 'repository:/path'

- name: Install the latest version of a package
  community.general.swdepot:
    name: unzip
    state: latest
    depot: 'repository:/path'

- name: Remove a package
  community.general.swdepot:
    name: unzip
    state: absent

