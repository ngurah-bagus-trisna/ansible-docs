> MODULE [1mcommunity.general.lvg_rename[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lvg_rename.py)

  This module renames volume groups using the `vgchange' command.

[1mOPTIONS[0m (red indicates it is required):

   [1mvg[0m      The name or UUID of the source VG.
           See `vgrename(8)' for valid values.
        type: str

   [1mvg_new[0m  The new name of the VG.
           See `lvm(8)' for valid names.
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

[1mNOTES:[0m
      * This module does not modify VG renaming-related
        configurations like `fstab' entries or boot parameters.

[1mSEE ALSO:[0m
      * Module community.general.lvg

[1mAUTHOR[0m: Laszlo Szomor (@lszomor)

[1mEXAMPLES:[0m
- name: Rename a VG by name
  community.general.lvg_rename:
    vg: vg_orig_name
    vg_new: vg_new_name

- name: Rename a VG by UUID
  community.general.lvg_rename:
    vg_uuid: SNgd0Q-rPYa-dPB8-U1g6-4WZI-qHID-N7y9Vj
    vg_new: vg_new_name

