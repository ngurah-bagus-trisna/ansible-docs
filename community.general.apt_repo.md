> MODULE [1mcommunity.general.apt_repo[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/apt_repo.py)

  Manages APT repositories using `apt-repo' tool.
  See https://www.altlinux.org/Apt-repo for details about `apt-repo'.

[1mOPTIONS[0m (red indicates it is required):

   remove_others  Remove other then added repositories.
                  Used if `state=present'.
        default: false
        type: bool

   [1mrepo[0m    Name of the repository to add or remove.
        type: str

   state   Indicates the desired repository state.
        choices: [absent, present]
        default: present
        type: str

   update  Update the package database after changing repositories.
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

[1mNOTES:[0m
      * This module works on ALT based distros.
      * Does NOT support checkmode, due to a limitation in
        `apt-repo' tool.

[1mAUTHOR[0m: Mikhail Gordeev (@obirvalger)

[1mEXAMPLES:[0m
- name: Remove all repositories
  community.general.apt_repo:
    repo: all
    state: absent

- name: Add repository `Sisysphus` and remove other repositories
  community.general.apt_repo:
    repo: Sisysphus
    state: present
    remove_others: true

- name: Add local repository `/space/ALT/Sisyphus` and update package cache
  community.general.apt_repo:
    repo: copy:///space/ALT/Sisyphus
    state: present
    update: true

