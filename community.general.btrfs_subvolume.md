> MODULE [1mcommunity.general.btrfs_subvolume[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/btrfs_subvolume.py)

  Creates, updates and deletes btrfs subvolumes and snapshots.

[1mOPTIONS[0m (red indicates it is required):

   automount  Allow the module to temporarily mount the targeted btrfs
              filesystem in order to validate the current state and
              make any required changes.
        default: false
        type: bool

   default  Make the subvolume specified by `name' the filesystem's
            default subvolume.
        default: false
        type: bool

   filesystem_device  A block device contained within the btrfs
                      filesystem to be targeted.
                      Useful when multiple btrfs filesystems are
                      present to specify which filesystem should be
                      targeted.
        default: null
        type: path

   filesystem_label  A descriptive label assigned to the btrfs
                     filesystem to be targeted.
                     Useful when multiple btrfs filesystems are
                     present to specify which filesystem should be
                     targeted.
        default: null
        type: str

   filesystem_uuid  A unique identifier assigned to the btrfs
                    filesystem to be targeted.
                    Useful when multiple btrfs filesystems are present
                    to specify which filesystem should be targeted.
        default: null
        type: str

   [1mname[0m    Name of the subvolume/snapshot to be targeted.
        type: str

   recursive  When true, indicates that parent/child subvolumes should
              be created/removedas necessary to complete the operation
              (for `state=present' and `state=absent' respectively).
        default: false
        type: bool

   snapshot_conflict  Policy defining behavior when a subvolume
                      already exists at the path of the requested
                      snapshot.
                      `skip' - Create a snapshot only if a subvolume
                      does not yet exist at the target location,
                      otherwise indicate that no change is required.
                      Warning, this option does not yet verify that
                      the target subvolume was generated from a
                      snapshot of the requested source.
                      `clobber' - If a subvolume already exists at the
                      requested location, delete it first. This option
                      is not idempotent and will result in a new
                      snapshot being generated on every execution.
                      `error' - If a subvolume already exists at the
                      requested location, return an error. This option
                      is not idempotent and will result in an error on
                      replay of the module.
        choices: [skip, clobber, error]
        default: skip
        type: str

   snapshot_source  Identifies the source subvolume for the created
                    snapshot.
                    Infers that the created subvolume is a snapshot.
        default: null
        type: str

   state   Indicates the current state of the targeted subvolume.
        choices: [absent, present]
        default: present
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - In some scenarios it may erroneously report intermediate subvolumes being created.
          After mounting, if a directory like file is found where the subvolume would have
          been created, the operation is skipped.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * If any or all of the options `filesystem_device',
        `filesystem_label' or `filesystem_uuid' parameters are
        provided, there is expected to be a matching btrfs
        filesystem. If none are provided and only a single btrfs
        filesystem exists or only a single btrfs filesystem is
        mounted, that filesystem will be used; otherwise, the
        module will take no action and return an error.

[1mAUTHOR[0m: Gregory Furlong (@gnfzdz)

[1mEXAMPLES:[0m
- name: Create a @home subvolume under the root subvolume
  community.general.btrfs_subvolume:
    name: /@home
    filesystem_device: /dev/vda2

- name: Remove the @home subvolume if it exists
  community.general.btrfs_subvolume:
    name: /@home
    state: absent
    filesystem_device: /dev/vda2

- name: Create a snapshot of the root subvolume named @
  community.general.btrfs_subvolume:
    name: /@
    snapshot_source: /
    filesystem_device: /dev/vda2

- name: Create a snapshot of the root subvolume and make it the new default subvolume
  community.general.btrfs_subvolume:
    name: /@
    snapshot_source: /
    default: Yes
    filesystem_device: /dev/vda2

- name: Create a snapshot of the /@ subvolume and recursively creating intermediate subvolumes as required
  community.general.btrfs_subvolume:
    name: /@snapshots/@2022_06_09
    snapshot_source: /@
    recursive: true
    filesystem_device: /dev/vda2

- name: Remove the /@ subvolume and recursively delete child subvolumes as required
  community.general.btrfs_subvolume:
    name: /@snapshots/@2022_06_09
    snapshot_source: /@
    recursive: true
    filesystem_device: /dev/vda2

[1mRETURN VALUES:[0m

   filesystem  A summary of the final state of the targeted btrfs
               filesystem.
        returned: success
        type: dict
        contains:

           default_subvolume  The ID of the filesystem's default
                              subvolume.
          returned: success and if filesystem is mounted
          sample: 5
          type: int

           devices  A list of devices assigned to the filesystem.
          returned: success
          sample: [/dev/sda1, /dev/sdb1]
          type: list

           label  An optional label assigned to the filesystem.
          returned: success
          sample: Tank
          type: str

           subvolumes  A list of dicts containing metadata for all of
                       the filesystem's subvolumes.
          elements: dict
          returned: success and if filesystem is mounted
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
          returned: success
          sample: 96c9c605-1454-49b8-a63a-15e2584c208e
          type: str

   modifications  A list where each element describes a change made to
                  the target btrfs filesystem.
        elements: str
        returned: Success
        type: list

   target_subvolume_id  The ID of the subvolume specified with the
                        `name' parameter, either pre-existing or
                        created as part of module execution.
        returned: Success and subvolume exists after module execution
        sample: 257
        type: int

