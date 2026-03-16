> MODULE [1mcommunity.general.aix_lvol[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/aix_lvol.py)

  This module creates, removes or resizes AIX logical volumes.
  Inspired by lvol module.

[1mOPTIONS[0m (red indicates it is required):

   copies  The number of copies of the logical volume.
           Maximum copies are 3.
        default: 1
        type: int

   [1mlv[0m      The name of the logical volume.
        type: str

   lv_type  The type of the logical volume.
        default: jfs2
        type: str

   opts    Free-form options to be passed to the mklv command.
        default: ''
        type: str

   policy  Sets the interphysical volume allocation policy.
           `maximum' allocates logical partitions across the maximum
           number of physical volumes.
           `minimum' allocates logical partitions across the minimum
           number of physical volumes.
        choices: [maximum, minimum]
        default: maximum
        type: str

   pvs     A list of physical volumes, for example `hdisk1,hdisk2'.
        default: []
        elements: str
        type: list

   size    The size of the logical volume with one of the [MGT] units.
        default: null
        type: str

   state   Control if the logical volume exists. If `present' and the
           volume does not already exist then the `size' option is
           required.
        choices: [absent, present]
        default: present
        type: str

   [1mvg[0m      The volume group this logical volume is part of.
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

[1mAUTHOR[0m: Alain Dejoux (@adejoux)

[1mEXAMPLES:[0m
- name: Create a logical volume of 512M
  community.general.aix_lvol:
    vg: testvg
    lv: testlv
    size: 512M

- name: Create a logical volume of 512M with disks hdisk1 and hdisk2
  community.general.aix_lvol:
    vg: testvg
    lv: test2lv
    size: 512M
    pvs: [hdisk1, hdisk2]

- name: Create a logical volume of 512M mirrored
  community.general.aix_lvol:
    vg: testvg
    lv: test3lv
    size: 512M
    copies: 2

- name: Create a logical volume of 1G with a minimum placement policy
  community.general.aix_lvol:
    vg: rootvg
    lv: test4lv
    size: 1G
    policy: minimum

- name: Create a logical volume with special options like mirror pool
  community.general.aix_lvol:
    vg: testvg
    lv: testlv
    size: 512M
    opts: -p copy1=poolA -p copy2=poolB

- name: Extend the logical volume to 1200M
  community.general.aix_lvol:
    vg: testvg
    lv: test4lv
    size: 1200M

- name: Remove the logical volume
  community.general.aix_lvol:
    vg: testvg
    lv: testlv
    state: absent

[1mRETURN VALUES:[0m

   msg     A friendly message describing the task result.
        returned: always
        sample: Logical volume testlv created.
        type: str

