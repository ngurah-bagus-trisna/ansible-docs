> MODULE [1mcommunity.general.lbu[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lbu.py)

  Manage Local Backup Utility of Alpine Linux in run-from-RAM mode.

[1mOPTIONS[0m (red indicates it is required):

   commit  Control whether to commit changed files.
        default: null
        type: bool

   exclude  List of paths to exclude.
        default: null
        elements: str
        type: list

   include  List of paths to include.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Kaarle Ritvanen (@kunkku)

[1mEXAMPLES:[0m
# Commit changed files (if any)
- name: Commit
  community.general.lbu:
    commit: true

# Exclude path and commit
- name: Exclude directory
  community.general.lbu:
    commit: true
    exclude:
      - /etc/opt

# Include paths without committing
- name: Include file and directory
  community.general.lbu:
    include:
      - /root/.ssh/authorized_keys
      - /var/lib/misc

[1mRETURN VALUES:[0m

   msg     Error message.
        returned: on failure
        type: str

