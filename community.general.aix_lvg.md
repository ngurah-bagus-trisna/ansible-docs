> MODULE [1mcommunity.general.aix_lvg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/aix_lvg.py)

  This module creates, removes or resize volume groups on AIX LVM.

[1mOPTIONS[0m (red indicates it is required):

   force   Force volume group creation.
        default: false
        type: bool

   pp_size  The size of the physical partition in megabytes.
        default: null
        type: int

   pvs     List of comma-separated devices to use as physical devices
           in this volume group.
           Required when creating or extending (`present' state) the
           volume group.
           If not informed reducing (`absent' state) the volume group
           will be removed.
        default: null
        elements: str
        type: list

   state   Control if the volume group exists and volume group AIX
           state varyonvg `varyon' or varyoffvg `varyoff'.
        choices: [absent, present, varyoff, varyon]
        default: present
        type: str

   [1mvg[0m      The name of the volume group.
        type: str

   vg_type  The type of the volume group.
        choices: [big, normal, scalable]
        default: normal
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

[1mNOTES:[0m
      * AIX will permit remove VG only if all LV/Filesystems are
        not busy.
      * Module does not modify PP size for already present
        volume group.

[1mAUTHOR[0m: Kairo Araujo (@kairoaraujo)

[1mEXAMPLES:[0m
- name: Create a volume group datavg
  community.general.aix_lvg:
    vg: datavg
    pp_size: 128
    vg_type: scalable
    state: present

- name: Removing a volume group datavg
  community.general.aix_lvg:
    vg: datavg
    state: absent

- name: Extending rootvg
  community.general.aix_lvg:
    vg: rootvg
    pvs: hdisk1
    state: present

- name: Reducing rootvg
  community.general.aix_lvg:
    vg: rootvg
    pvs: hdisk1
    state: absent

