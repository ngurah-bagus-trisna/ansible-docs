> MODULE [1mcommunity.general.filesystem[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/filesystem.py)

  This module creates a filesystem.

[1mOPTIONS[0m (red indicates it is required):

   [1mdev[0m     Target path to block device (Linux) or character device
           (FreeBSD) or regular file (both).
           When setting Linux-specific filesystem types on FreeBSD,
           this module only works when applying to regular files, aka
           disk images.
           Currently `lvm' (Linux-only) and `ufs' (FreeBSD-only) do
           not support a regular file as their target `dev'.
           Support for character devices on FreeBSD has been added in
           community.general 3.4.0.
        aliases: [device]
        type: path

   force   If `true', allows to create new filesystem on devices that
           already has filesystem.
        default: false
        type: bool

   fstype  Filesystem type to be created. This option is required with
           `state=present' (or if `state' is omitted).
           Ufs support has been added in community.general 3.4.0.
           Bcachefs support has been added in community.general 8.6.0.
        aliases: [type]
        choices: [bcachefs, btrfs, ext2, ext3, ext4, ext4dev, f2fs, lvm, ocfs2, reiserfs, xfs, vfat,
          swap, ufs]
        default: null
        type: str

   opts    List of options to be passed to `mkfs' command.
        default: null
        type: str

   resizefs  If `true', if the block device and filesystem size
             differ, grow the filesystem into the space.
             Supported for `bcachefs', `btrfs', `ext2', `ext3',
             `ext4', `ext4dev', `f2fs', `lvm', `xfs', `ufs' and `vfat'
             filesystems. Attempts to resize other filesystem types
             will fail.
             XFS Will only grow if mounted. Currently, the module is
             based on commands from `util-linux' package to perform
             operations, so resizing of XFS is not supported on
             FreeBSD systems.
             VFAT will likely fail if `fatresize < 1.04'.
             Mutually exclusive with `uuid'.
        default: false
        type: bool

   state   If `state=present', the filesystem is created if it does
           not already exist, that is the default behaviour if `state'
           is omitted.
           If `state=absent', filesystem signatures on `dev' are wiped
           if it contains a filesystem (as known by `blkid').
           When `state=absent', all other options but `dev' are
           ignored, and the module does not fail if the device `dev'
           does not actually exist.
        choices: [present, absent]
        default: present
        type: str

   uuid    Set filesystem's UUID to the given value.
           The UUID options specified in `opts' take precedence over
           this value.
           See xfs_admin(8) (`xfs'), tune2fs(8) (`ext2', `ext3',
           `ext4', `ext4dev') for possible values.
           For `fstype=lvm' the value is ignored, it resets the PV
           UUID if set.
           Supported for `fstype' being one of `bcachefs', `ext2',
           `ext3', `ext4', `ext4dev', `lvm', or `xfs'.
           This is [1mnot idempotent[0m. Specifying this option will
           always result in a change.
           Mutually exclusive with `resizefs'.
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

[1mNOTES:[0m
      * Potential filesystems on `dev' are checked using
        `blkid'. In case `blkid' is unable to detect a
        filesystem (and in case `fstyp' on FreeBSD is also
        unable to detect a filesystem), this filesystem is
        overwritten even if `force' is `false'.
      * On FreeBSD systems, both `e2fsprogs' and `util-linux'
        packages provide a `blkid' command that is compatible
        with this module. However, these packages conflict with
        each other, and only the `util-linux' package provides
        the command required to not fail when `state=absent'.

[1mSEE ALSO:[0m
      * Module community.general.filesize
      * Module ansible.posix.mount
      * xfs_admin(8) manpage for Linux
           Manual page of the GNU/Linux's xfs_admin
           implementation.
           https://man7.org/linux/man-pages/man8/xfs_admin.8.html
      * tune2fs(8) manpage for Linux
           Manual page of the GNU/Linux's tune2fs
           implementation.
           https://man7.org/linux/man-pages/man8/tune2fs.8.html

[1mREQUIREMENTS:[0m  Uses specific tools related to the `fstype' for
        creating or resizing a filesystem (from
        packages e2fsprogs, xfsprogs, dosfstools, and
        so on)., Uses generic tools mostly related to
        the Operating System (Linux or FreeBSD) or
        available on both, as `blkid'., On FreeBSD,
        either `util-linux' or `e2fsprogs' package is
        required.


[1mAUTHOR[0m: Alexander Bulimov (@abulimov), quidame (@quidame)

[1mEXAMPLES:[0m
- name: Create a ext2 filesystem on /dev/sdb1
  community.general.filesystem:
    fstype: ext2
    dev: /dev/sdb1

- name: Create a ext4 filesystem on /dev/sdb1 and check disk blocks
  community.general.filesystem:
    fstype: ext4
    dev: /dev/sdb1
    opts: -cc

- name: Blank filesystem signature on /dev/sdb1
  community.general.filesystem:
    dev: /dev/sdb1
    state: absent

- name: Create a filesystem on top of a regular file
  community.general.filesystem:
    dev: /path/to/disk.img
    fstype: vfat

- name: Reset an xfs filesystem UUID on /dev/sdb1
  community.general.filesystem:
    fstype: xfs
    dev: /dev/sdb1
    uuid: generate

- name: Reset an ext4 filesystem UUID on /dev/sdb1
  community.general.filesystem:
    fstype: ext4
    dev: /dev/sdb1
    uuid: random

- name: Reset an LVM filesystem (PV) UUID on /dev/sdc
  community.general.filesystem:
    fstype: lvm
    dev: /dev/sdc
    uuid: random

