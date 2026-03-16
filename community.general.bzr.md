> MODULE [1mcommunity.general.bzr[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bzr.py)

  Manage `bzr' branches to deploy files or software.

[1mOPTIONS[0m (red indicates it is required):

   [1mdest[0m    Absolute path of where the branch should be cloned to.
        type: path

   executable  Path to bzr executable to use. If not supplied, the
               normal mechanism for resolving binary paths will be
               used.
        default: null
        type: str

   force   If `true', any modified files in the working tree will be
           discarded.
        default: false
        type: bool

   [1mname[0m    SSH or HTTP protocol address of the parent branch.
        aliases: [parent]
        type: str

   version  What version of the branch to clone. This can be the bzr
            revno or revid.
        default: head
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: André Paramés (@andreparames)

[1mEXAMPLES:[0m
- name: Checkout
  community.general.bzr:
    name: bzr+ssh://foosball.example.org/path/to/branch
    dest: /srv/checkout
    version: 22

