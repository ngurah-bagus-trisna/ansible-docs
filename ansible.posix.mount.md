> MODULE [1mansible.posix.mount[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/mount.py)

  This module controls active and configured mount points in
  `/etc/fstab'.

[1mOPTIONS[0m (red indicates it is required):

   backup  Create a backup file including the timestamp information so
           you can get the original file back if you somehow clobbered
           it incorrectly.
        default: false
        type: bool

   boot    Determines if the filesystem should be mounted on boot.
           Only applies to Solaris and Linux systems.
           For Solaris systems, `true' will set `yes' as the value of
           mount at boot in [4m/etc/vfstab[0m.
           For Linux, FreeBSD, NetBSD and OpenBSD systems, `false'
           will add `noauto' to mount options in [4m/etc/fstab[0m.
           To avoid mount option conflicts, if `noauto' specified in
           `opts', mount module will ignore `boot'.
           This parameter is ignored when [4mstate[0m is set to
           `ephemeral'.
        default: true
        type: bool

   dump    Dump (see fstab(5)).
           Note that if set to `null' and [4mstate[0m set to
           `present', it will cease to work and duplicate entries will
           be made with subsequent runs.
           Has no effect on Solaris systems or when used with
           `ephemeral'.
        default: '0'
        type: str

   fstab   File to use instead of `/etc/fstab'.
           You should not use this option unless you really know what
           you are doing.
           This might be useful if you need to configure mountpoints
           in a chroot environment.
           OpenBSD does not allow specifying alternate fstab files
           with mount so do not use this on OpenBSD with any state
           that operates on the live filesystem.
           This parameter defaults to /etc/fstab or /etc/vfstab on
           Solaris.
           This parameter is ignored when [4mstate[0m is set to
           `ephemeral'.
        default: null
        type: str

   fstype  Filesystem type.
           Required when [4mstate[0m is `present', `mounted' or
           `ephemeral'.
        default: null
        type: str

   opts    Mount options (see fstab(5), or vfstab(4) on Solaris).
        default: null
        type: str

   passno  Passno (see fstab(5)).
           Note that if set to `null' and [4mstate[0m set to
           `present', it will cease to work and duplicate entries will
           be made with subsequent runs.
           Deprecated on Solaris systems. Has no effect when used with
           `ephemeral'.
        default: '0'
        type: str

   [1mpath[0m    Path to the mount point (e.g. `/mnt/files').
           Before Ansible 2.3 this option was only usable as
           [4mdest[0m, [4mdestfile[0m and [4mname[0m.
        aliases: [name]
        type: path

   src     Device (or NFS volume, or something else) to be mounted on
           [4mpath[0m.
           Required when [4mstate[0m set to `present', `mounted' or
           `ephemeral'.
        default: null
        type: path

   [1mstate[0m   If `mounted', the device will be actively mounted and
           appropriately configured in [4mfstab[0m. If the mount
           point is not present, the mount point will be created.
           If `unmounted', the device will be unmounted without
           changing [4mfstab[0m.
           `present' only specifies that the device is to be
           configured in [4mfstab[0m and does not trigger or require
           a mount.
           `ephemeral' only specifies that the device is to be
           mounted, without changing [4mfstab[0m. If it is already
           mounted, a remount will be triggered. This will always
           return changed=True. If the mount point [4mpath[0m has
           already a device mounted on, and its source is different
           than [4msrc[0m, the module will fail to avoid unexpected
           unmount or mount point override. If the mount point is not
           present, the mount point will be created. The [4mfstab[0m
           is completely ignored. This option is added in version
           1.5.0.
           `absent' specifies that the device mount's entry will be
           removed from [4mfstab[0m and will also unmount the device
           and remove the mount point.
           `remounted' specifies that the device will be remounted for
           when you want to force a refresh on the mount itself (added
           in 2.9). This will always return changed=true. If
           [4mopts[0m is set, the options will be applied to the
           remount, but will not change [4mfstab[0m.  Additionally,
           if [4mopts[0m is set, and the remount command fails, the
           module will error to prevent unexpected mount changes.  Try
           using `mounted' instead to work around this issue.
           `remounted' expects the mount point to be present in the
           [4mfstab[0m. To remount a mount point not registered in
           [4mfstab[0m, use `ephemeral' instead, especially with BSD
           nodes.
           `absent_from_fstab' specifies that the device mount's entry
           will be removed from [4mfstab[0m. This option does not
           unmount it or delete the mountpoint.
        choices: [absent, absent_from_fstab, mounted, present, unmounted, remounted, ephemeral]
        type: str

[1mNOTES:[0m
      * As of Ansible 2.3, the [4mname[0m option has been
        changed to [4mpath[0m as default, but [4mname[0m
        still works as well.
      * Using `remounted' with [4mopts[0m set may create
        unexpected results based on the existing options already
        defined on mount, so care should be taken to ensure that
        conflicting options are not present before hand.

[1mAUTHOR[0m: Ansible Core Team, Seth Vidal (@skvidal)

[1mEXAMPLES:[0m
# Before 2.3, option 'name' was used instead of 'path'
- name: Mount DVD read-only
  ansible.posix.mount:
    path: /mnt/dvd
    src: /dev/sr0
    fstype: iso9660
    opts: ro,noauto
    state: present

- name: Mount up device by label
  ansible.posix.mount:
    path: /srv/disk
    src: LABEL=SOME_LABEL
    fstype: ext4
    state: present

- name: Mount up device by UUID
  ansible.posix.mount:
    path: /home
    src: UUID=b3e48f45-f933-4c8e-a700-22a159ec9077
    fstype: xfs
    opts: noatime
    state: present

- name: Unmount a mounted volume
  ansible.posix.mount:
    path: /tmp/mnt-pnt
    state: unmounted

- name: Remount a mounted volume
  ansible.posix.mount:
    path: /tmp/mnt-pnt
    state: remounted

# The following will not save changes to fstab, and only be temporary until
# a reboot, or until calling "state: unmounted" followed by "state: mounted"
# on the same "path"
- name: Remount a mounted volume and append exec to the existing options
  ansible.posix.mount:
    path: /tmp
    state: remounted
    opts: exec

- name: Mount and bind a volume
  ansible.posix.mount:
    path: /system/new_volume/boot
    src: /boot
    opts: bind
    state: mounted
    fstype: none

- name: Mount an NFS volume
  ansible.posix.mount:
    src: 192.168.1.100:/nfs/ssd/shared_data
    path: /mnt/shared_data
    opts: rw,sync,hard
    state: mounted
    fstype: nfs

- name: Mount NFS volumes with noauto according to boot option
  ansible.posix.mount:
    src: 192.168.1.100:/nfs/ssd/shared_data
    path: /mnt/shared_data
    opts: rw,sync,hard
    boot: false
    state: mounted
    fstype: nfs

- name: Mount ephemeral SMB volume
  ansible.posix.mount:
    src: //192.168.1.200/share
    path: /mnt/smb_share
    opts: "rw,vers=3,file_mode=0600,dir_mode=0700,dom={{ ad_domain }},username={{ ad_username }},password={{ ad_password }}"
    fstype: cifs
    state: ephemeral

