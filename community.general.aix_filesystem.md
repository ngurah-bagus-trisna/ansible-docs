> MODULE [1mcommunity.general.aix_filesystem[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/aix_filesystem.py)

  This module creates, removes, mount and unmount LVM and NFS file
  system for AIX using `/etc/filesystems'.
  For LVM file systems is possible to resize a file system.

[1mOPTIONS[0m (red indicates it is required):

   account_subsystem  Specifies whether the file system is to be
                      processed by the accounting subsystem.
        default: false
        type: bool

   attributes  Specifies attributes for files system separated by
               comma.
        default: [agblksize=4096, isnapshot=no]
        elements: str
        type: list

   auto_mount  File system is automatically mounted at system restart.
        default: true
        type: bool

   device  Logical volume (LV) device name or remote export device to
           create a NFS file system.
           It is used to create a file system on an already existing
           logical volume or the exported NFS file system.
           If not mentioned a new logical volume name will be created
           following AIX standards (LVM).
        default: null
        type: str

   [1mfilesystem[0m  Specifies the mount point, which is the directory where
               the file system will be mounted.
        type: str

   fs_type  Specifies the virtual file system type.
        default: jfs2
        type: str

   mount_group  Specifies the mount group.
        default: null
        type: str

   nfs_server  Specifies a Network File System (NFS) server.
        default: null
        type: str

   permissions  Set file system permissions. `rw' (read-write) or `ro'
                (read-only).
        choices: [ro, rw]
        default: rw
        type: str

   rm_mount_point  Removes the mount point directory when used with
                   state `absent'.
        default: false
        type: bool

   size    Specifies the file system size.
           For already `present' it will be resized.
           512-byte blocks, Megabytes or Gigabytes. If the value has M
           specified it will be in Megabytes. If the value has G
           specified it will be in Gigabytes.
           If no M or G the value will be 512-byte blocks.
           If "+" is specified in begin of value, the value will be
           added.
           If "-" is specified in begin of value, the value will be
           removed.
           If "+" or "-" is not specified, the total value will be the
           specified.
           Size will respects the LVM AIX standards.
        default: null
        type: str

   state   Controls the file system state.
           `present' check if file system exists, creates or resize.
           `absent' removes existing file system if already
           `unmounted'.
           `mounted' checks if the file system is mounted or mount the
           file system.
           `unmounted' check if the file system is unmounted or
           unmount the file system.
        choices: [absent, mounted, present, unmounted]
        default: present
        type: str

   vg      Specifies an existing volume group (VG).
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
      * For more `attributes', please check "crfs" AIX manual.

[1mAUTHOR[0m: Kairo Araujo (@kairoaraujo)

[1mEXAMPLES:[0m
- name: Create filesystem in a previously defined logical volume.
  community.general.aix_filesystem:
    device: testlv
    filesystem: /testfs
    state: present

- name: Creating NFS filesystem from nfshost.
  community.general.aix_filesystem:
    device: /home/ftp
    nfs_server: nfshost
    filesystem: /home/ftp
    state: present

- name: Creating a new file system without a previously logical volume.
  community.general.aix_filesystem:
    filesystem: /newfs
    size: 1G
    state: present
    vg: datavg

- name: Unmounting /testfs.
  community.general.aix_filesystem:
    filesystem: /testfs
    state: unmounted

- name: Resizing /mksysb to +512M.
  community.general.aix_filesystem:
    filesystem: /mksysb
    size: +512M
    state: present

- name: Resizing /mksysb to 11G.
  community.general.aix_filesystem:
    filesystem: /mksysb
    size: 11G
    state: present

- name: Resizing /mksysb to -2G.
  community.general.aix_filesystem:
    filesystem: /mksysb
    size: -2G
    state: present

- name: Remove NFS filesystem /home/ftp.
  community.general.aix_filesystem:
    filesystem: /home/ftp
    rm_mount_point: true
    state: absent

- name: Remove /newfs.
  community.general.aix_filesystem:
    filesystem: /newfs
    rm_mount_point: true
    state: absent

[1mRETURN VALUES:[0m

   changed  Return changed for aix_filesystems actions as true or
            false.
        returned: always
        type: bool

   msg     Return message regarding the action.
        returned: always
        type: str

