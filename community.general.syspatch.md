> MODULE [1mcommunity.general.syspatch[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/syspatch.py)

  Manage OpenBSD system patches using syspatch.

[1mOPTIONS[0m (red indicates it is required):

   revert  Revert system patches.
        choices: [all, one]
        default: null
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

[1mAUTHOR[0m: Andrew Klaus (@precurse)

[1mEXAMPLES:[0m
- name: Apply all available system patches
  community.general.syspatch:

- name: Revert last patch
  community.general.syspatch:
    revert: one

- name: Revert all patches
  community.general.syspatch:
    revert: all

# NOTE: You can reboot automatically if a patch requires it:
- name: Apply all patches and store result
  community.general.syspatch:
  register: syspatch

- name: Reboot if patch requires it
  ansible.builtin.reboot:
  when: syspatch.reboot_needed

[1mRETURN VALUES:[0m

   rc      The command return code (0 means success).
        returned: always
        type: int

   reboot_needed  Whether or not a reboot is required after an update.
        returned: always
        sample: true
        type: bool

   stderr  `syspatch' standard error.
        returned: always
        sample: 'syspatch: need root privileges'
        type: str

   stdout  `syspatch' standard output.
        returned: always
        sample: 001_rip6cksum
        type: str

