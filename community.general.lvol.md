> MODULE [1mcommunity.general.lvol[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lvol.py)

  This module creates, removes or resizes logical volumes.

[1mOPTIONS[0m (red indicates it is required):

   active  Whether the volume is active and visible to the host.
        default: true
        type: bool

   force   Shrink or remove operations of volumes requires this
           switch. Ensures that filesystems never get
           corrupted/destroyed by mistake.
        default: false
        type: bool

   lv      The name of the logical volume.
        default: null
        type: str

   opts    Free-form options to be passed to the lvcreate command.
        default: null
        type: str

   pvs     List of physical volumes (for example `/dev/sda,
           /dev/sdb').
        default: null
        elements: str
        type: list

   resizefs  Resize the underlying filesystem together with the
             logical volume.
             Supported for `ext2', `ext3', `ext4', `reiserfs' and
             `XFS' filesystems. Attempts to resize other filesystem
             types result in failure.
        default: false
        type: bool

   shrink  Shrink if current size is higher than size requested.
        default: true
        type: bool

   size    The size of the logical volume, according to lvcreate(8)
           `--size', by default in megabytes or optionally with one of
           [bBsSkKmMgGtTpPeE] units; or according to lvcreate(8)
           `--extents' as a percentage of [VG|PVS|FREE|ORIGIN]; Float
           values must begin with a digit.
           When resizing, apart from specifying an absolute size you
           may, according to lvextend(8)|lvreduce(8) `--size', specify
           the amount to extend the logical volume with the prefix `+'
           or the amount to reduce the logical volume by with prefix
           `-'.
           Resizing using `+' or `-' was not supported prior to
           community.general 3.0.0.
           Please note that when using `+', `-', or percentage of
           FREE, the module is [1mnot idempotent[0m.
        default: null
        type: str

   snapshot  The name of a snapshot volume to be configured. When
             creating a snapshot volume, the `lv' parameter specifies
             the origin volume.
        default: null
        type: str

   state   Control if the logical volume exists. If `present' and the
           volume does not already exist then the `size' option is
           required.
        choices: [absent, present]
        default: present
        type: str

   thinpool  The thin pool volume name. When you want to create a thin
             provisioned volume, specify a thin pool volume name.
        default: null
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

[1mNOTES:[0m
      * You must specify lv (when managing the state of logical
        volumes) or thinpool (when managing a thin provisioned
        volume).

[1mAUTHOR[0m: Jeroen Hoekx (@jhoekx), Alexander Bulimov (@abulimov), Raoul Baudach (@unkaputtbar112), Ziga Kern (@zigaSRC)

[1mEXAMPLES:[0m
- name: Create a logical volume of 512m
  community.general.lvol:
    vg: firefly
    lv: test
    size: 512

- name: Create a logical volume of 512m with disks /dev/sda and /dev/sdb
  community.general.lvol:
    vg: firefly
    lv: test
    size: 512
    pvs:
      - /dev/sda
      - /dev/sdb

- name: Create cache pool logical volume
  community.general.lvol:
    vg: firefly
    lv: lvcache
    size: 512m
    opts: --type cache-pool

- name: Create a logical volume of 512g.
  community.general.lvol:
    vg: firefly
    lv: test
    size: 512g

- name: Create a logical volume the size of all remaining space in the volume group
  community.general.lvol:
    vg: firefly
    lv: test
    size: 100%FREE

- name: Create a logical volume with special options
  community.general.lvol:
    vg: firefly
    lv: test
    size: 512g
    opts: -r 16

- name: Extend the logical volume to 1024m.
  community.general.lvol:
    vg: firefly
    lv: test
    size: 1024

- name: Extend the logical volume to consume all remaining space in the volume group
  community.general.lvol:
    vg: firefly
    lv: test
    size: +100%FREE

- name: Extend the logical volume by given space
  community.general.lvol:
    vg: firefly
    lv: test
    size: +512M

- name: Extend the logical volume to take all remaining space of the PVs and resize the underlying filesystem
  community.general.lvol:
    vg: firefly
    lv: test
    size: 100%PVS
    resizefs: true

- name: Resize the logical volume to % of VG
  community.general.lvol:
    vg: firefly
    lv: test
    size: 80%VG
    force: true

- name: Reduce the logical volume to 512m
  community.general.lvol:
    vg: firefly
    lv: test
    size: 512
    force: true

- name: Reduce the logical volume by given space
  community.general.lvol:
    vg: firefly
    lv: test
    size: -512M
    force: true

- name: Set the logical volume to 512m and do not try to shrink if size is lower than current one
  community.general.lvol:
    vg: firefly
    lv: test
    size: 512
    shrink: false

- name: Remove the logical volume.
  community.general.lvol:
    vg: firefly
    lv: test
    state: absent
    force: true

- name: Create a snapshot volume of the test logical volume.
  community.general.lvol:
    vg: firefly
    lv: test
    snapshot: snap1
    size: 100m

- name: Deactivate a logical volume
  community.general.lvol:
    vg: firefly
    lv: test
    active: false

- name: Create a deactivated logical volume
  community.general.lvol:
    vg: firefly
    lv: test
    size: 512g
    active: false

- name: Create a thin pool of 512g
  community.general.lvol:
    vg: firefly
    thinpool: testpool
    size: 512g

- name: Create a thin volume of 128g
  community.general.lvol:
    vg: firefly
    lv: test
    thinpool: testpool
    size: 128g

