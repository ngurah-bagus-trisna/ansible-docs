> MODULE [1mcommunity.general.btrfs_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/btrfs_info.py)

  Query status of available btrfs filesystems, including UUID, label,
  subvolumes and mountpoints.

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Gregory Furlong (@gnfzdz)

[1mEXAMPLES:[0m
- name: Query information about mounted btrfs filesystems
  community.general.btrfs_info:
  register: my_btrfs_info

[1mRETURN VALUES:[0m

   filesystems  Summaries of the current state for all btrfs
                filesystems found on the target host.
        elements: dict
        returned: success
        type: list
        contains:

           default_subvolume  The ID of the filesystem's default
                              subvolume.
          sample: 5
          type: int

           devices  A list of devices assigned to the filesystem.
          sample: [/dev/sda1, /dev/sdb1]
          type: list

           label  An optional label assigned to the filesystem.
          sample: Tank
          type: str

           subvolumes  A list of dicts containing metadata for all of
                       the filesystem's subvolumes.
          elements: dict
          type: list
          contains:

             id  An identifier assigned to the subvolume, unique
                 within the containing filesystem.
            sample: 256
            type: int

             mountpoints  Paths where the subvolume is mounted on the
                          targeted host.
            sample: [/home]
            type: list

             parent  The identifier of this subvolume's parent.
            sample: 5
            type: int

             path  The full path of the subvolume relative to the
                   btrfs fileystem's root.
            sample: /@home
            type: str

           uuid  A unique identifier assigned to the filesystem.
          sample: 96c9c605-1454-49b8-a63a-15e2584c208e
          type: str

