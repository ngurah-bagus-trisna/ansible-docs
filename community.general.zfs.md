> MODULE [1mcommunity.general.zfs[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/zfs.py)

  Manages ZFS file systems, volumes, clones and snapshots.

[1mOPTIONS[0m (red indicates it is required):

   extra_zfs_properties  A dictionary of zfs properties to be set.
                         See the zfs(8) man page for more information.
        default: {}
        type: dict

   [1mname[0m    File system, snapshot or volume name, for example
           `rpool/myfs'.
        type: str

   origin  Snapshot from which to create a clone.
        default: null
        type: str

   [1mstate[0m   Whether to create (`present'), or remove (`absent') a file
           system, snapshot or volume. All parents/children are
           created/destroyed as needed to reach the desired state.
        choices: [absent, present]
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - In certain situations it may report a task as changed that is not reported as changed
          when `check_mode' is disabled.
        - For example, this might occur when the zpool `altroot' option is set or when a
          size is written using human-readable notation, such as `1M' or `1024K', instead
          of as an unqualified byte count, such as `1048576'.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

[1mAUTHOR[0m: Johan Wiren (@johanwiren)

[1mEXAMPLES:[0m
- name: Create a new file system called myfs in pool rpool with the setuid property turned off
  community.general.zfs:
    name: rpool/myfs
    state: present
    extra_zfs_properties:
      setuid: 'off'

- name: Create a new volume called myvol in pool rpool.
  community.general.zfs:
    name: rpool/myvol
    state: present
    extra_zfs_properties:
      volsize: 10M

- name: Create a snapshot of rpool/myfs file system.
  community.general.zfs:
    name: rpool/myfs@mysnapshot
    state: present

- name: Create a new file system called myfs2 with snapdir enabled
  community.general.zfs:
    name: rpool/myfs2
    state: present
    extra_zfs_properties:
      snapdir: enabled

- name: Create a new file system by cloning a snapshot
  community.general.zfs:
    name: rpool/cloned_fs
    state: present
    origin: rpool/myfs@mysnapshot

- name: Destroy a filesystem
  community.general.zfs:
    name: rpool/myfs
    state: absent

