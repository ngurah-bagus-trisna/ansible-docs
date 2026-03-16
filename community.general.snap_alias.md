> MODULE [1mcommunity.general.snap_alias[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/snap_alias.py)

  Manages snaps aliases.

[1mOPTIONS[0m (red indicates it is required):

   alias   Aliases to be created or removed.
        aliases: [aliases]
        default: null
        elements: str
        type: list

   name    Name of the snap.
        default: null
        type: str

   state   Desired state of the alias.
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
        support: full

[1mSEE ALSO:[0m
      * Module community.general.snap

[1mAUTHOR[0m: Alexei Znamensky (@russoz) <russoz@gmail.com>

[1mEXAMPLES:[0m
# Install "foo" and "bar" snap
- name: Create snap alias
  community.general.snap_alias:
    name: hello-world
    alias: hw

- name: Create multiple aliases
  community.general.snap_alias:
    name: hello-world
    aliases:
      - hw
      - hw2
      - hw3
    state: present # optional

- name: Remove one specific aliases
  community.general.snap_alias:
    name: hw
    state: absent

- name: Remove all aliases for snap
  community.general.snap_alias:
    name: hello-world
    state: absent

[1mRETURN VALUES:[0m

   snap_aliases  The snap aliases after execution. If called in check
                 mode, then the list represents the state before
                 execution.
        elements: str
        returned: always
        type: list

   version  Versions of snap components as reported by `snap version'.
        returned: always
        type: dict

