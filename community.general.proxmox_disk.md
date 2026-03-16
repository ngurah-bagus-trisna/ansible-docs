> MODULE [1mcommunity.general.proxmox_disk[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_disk.py)

  Allows you to perform some supported operations on a disk in
  Qemu(KVM) Virtual Machines in a Proxmox VE cluster.

[1mOPTIONS[0m (red indicates it is required):

   aio     AIO type to use.
        choices: [native, threads, io_uring]
        default: null
        type: str

   [1mapi_host[0m  Specify the target host of the Proxmox VE cluster.
        type: str

   api_password  Specify the password to authenticate with.
                 You can use `PROXMOX_PASSWORD' environment variable.
        default: null
        type: str

   api_port  Specify the target port of the Proxmox VE cluster.
             Uses the `PROXMOX_PORT' environment variable if not
             specified.
        default: null
        type: int

   api_token_id  Specify the token ID.
                 Requires `proxmoxer>=1.1.0' to work.
        default: null
        type: str

   api_token_secret  Specify the token secret.
                     Requires `proxmoxer>=1.1.0' to work.
        default: null
        type: str

   [1mapi_user[0m  Specify the user to authenticate with.
        type: str

   backup  Whether the drive should be included when making backups.
        default: null
        type: bool

   bps_max_length  Maximum length of total r/w I/O bursts in seconds.
        default: null
        type: int

   bps_rd_max_length  Maximum length of read I/O bursts in seconds.
        default: null
        type: int

   bps_wr_max_length  Maximum length of write I/O bursts in seconds.
        default: null
        type: int

   bwlimit  Override I/O bandwidth limit (in KB/s).
            Used only when `state=moved'.
        default: null
        type: int

   cache   The drive's cache mode.
        choices: [none, writethrough, writeback, unsafe, directsync]
        default: null
        type: str

   create  With `create' flag you can control behavior of
           `state=present'.
           When `create=disabled' it will not create new disk (if not
           exists) but will update options in existing disk.
           When `create=regular' it will either create new disk (if
           not exists) or update options in existing disk.
           When `create=forced' it will always create new disk (if
           disk exists it will be detached and left unused).
        choices: [disabled, regular, forced]
        default: regular
        type: str

   cyls    Force the drive's physical geometry to have a specific
           cylinder count.
        default: null
        type: int

   delete_moved  Delete the original disk after successful copy.
                 By default the original disk is kept as unused disk.
                 Used only when `state=moved'.
        default: null
        type: bool

   detect_zeroes  Control whether to detect and try to optimize writes
                  of zeroes.
        default: null
        type: bool

   discard  Control whether to pass discard/trim requests to the
            underlying storage.
        choices: [ignore, 'on']
        default: null
        type: str

   [1mdisk[0m    The disk key (`unused[n]', `ide[n]', `sata[n]', `scsi[n]'
           or `virtio[n]') you want to operate on.
           Disk buses (IDE, SATA and so on) have fixed ranges of `n'
           that accepted by Proxmox API.
           For IDE: 0-3; for SCSI: 0-30; for SATA: 0-5; for VirtIO:
           0-15; for Unused: 0-255.
        type: str

   format  The drive's backing file's data format.
        choices: [raw, cow, qcow, qed, qcow2, vmdk, cloop]
        default: null
        type: str

   heads   Force the drive's physical geometry to have a specific head
           count.
        default: null
        type: int

   import_from  Import volume from this existing one.
                Volume string format.
                `<STORAGE>:<VMID>/<FULL_NAME>' or
                `<ABSOLUTE_PATH>/<FULL_NAME>'.
                Attention! Only root can use absolute paths.
                This parameter is mutually exclusive with `size'.
                Increase `timeout' parameter when importing large disk
                images or using slow storage.
        default: null
        type: str

   iops    Maximum total r/w I/O in operations per second.
           You can specify either total limit or per operation
           (mutually exclusive with `iops_rd' and `iops_wr').
        default: null
        type: int

   iops_max  Maximum unthrottled total r/w I/O pool in operations per
             second.
        default: null
        type: int

   iops_max_length  Maximum length of total r/w I/O bursts in seconds.
        default: null
        type: int

   iops_rd  Maximum read I/O in operations per second.
            You can specify either read or total limit (mutually
            exclusive with `iops').
        default: null
        type: int

   iops_rd_max  Maximum unthrottled read I/O pool in operations per
                second.
        default: null
        type: int

   iops_rd_max_length  Maximum length of read I/O bursts in seconds.
        default: null
        type: int

   iops_wr  Maximum write I/O in operations per second.
            You can specify either write or total limit (mutually
            exclusive with `iops').
        default: null
        type: int

   iops_wr_max  Maximum unthrottled write I/O pool in operations per
                second.
        default: null
        type: int

   iops_wr_max_length  Maximum length of write I/O bursts in seconds.
        default: null
        type: int

   iothread  Whether to use iothreads for this drive (only for SCSI
             and VirtIO).
        default: null
        type: bool

   iso_image  The ISO image to be mounted on the specified in `disk'
              CD-ROM.
              `media=cdrom' needs to be specified for this option to
              work.
              Use `<STORAGE>:iso/<ISO_NAME>' to mount ISO.
              Use `cdrom' to access the physical CD/DVD drive.
              Use `none' to unmount image from existent CD-ROM or
              create empty CD-ROM drive.
        default: null
        type: str

   mbps    Maximum total r/w speed in megabytes per second.
           Can be fractional but use with caution - fractionals less
           than 1 are not supported officially.
           You can specify either total limit or per operation
           (mutually exclusive with `mbps_rd' and `mbps_wr').
        default: null
        type: float

   mbps_max  Maximum unthrottled total r/w pool in megabytes per
             second.
        default: null
        type: float

   mbps_rd  Maximum read speed in megabytes per second.
            You can specify either read or total limit (mutually
            exclusive with `mbps').
        default: null
        type: float

   mbps_rd_max  Maximum unthrottled read pool in megabytes per second.
        default: null
        type: float

   mbps_wr  Maximum write speed in megabytes per second.
            You can specify either write or total limit (mutually
            exclusive with `mbps').
        default: null
        type: float

   mbps_wr_max  Maximum unthrottled write pool in megabytes per
                second.
        default: null
        type: float

   media   The drive's media type.
        choices: [cdrom, disk]
        default: null
        type: str

   name    The unique name of the VM.
           You can specify either `name' or `vmid' or both of them.
        default: null
        type: str

   queues  Number of queues (SCSI only).
        default: null
        type: int

   replicate  Whether the drive should considered for replication
              jobs.
        default: null
        type: bool

   rerror  Read error action.
        choices: [ignore, report, stop]
        default: null
        type: str

   ro      Whether the drive is read-only.
        default: null
        type: bool

   scsiblock  Whether to use scsi-block for full passthrough of host
              block device.
              Can lead to I/O errors in combination with low memory or
              high memory fragmentation on host.
        default: null
        type: bool

   secs    Force the drive's physical geometry to have a specific
           sector count.
        default: null
        type: int

   serial  The drive's reported serial number, url-encoded, up to 20
           bytes long.
        default: null
        type: str

   shared  Mark this locally-managed volume as available on all nodes.
           This option does not share the volume automatically, it
           assumes it is shared already!
        default: null
        type: bool

   size    Desired volume size in GB to allocate when `state=present'
           (specify `size' without suffix).
           New (or additional) size of volume when `state=resized'.
           With the `+' sign the value is added to the actual size of
           the volume and without it, the value is taken as an
           absolute one.
        default: null
        type: str

   snapshot  Control qemu's snapshot mode feature.
             If activated, changes made to the disk are temporary and
             will be discarded when the VM is shutdown.
        default: null
        type: bool

   ssd     Whether to expose this drive as an SSD, rather than a
           rotational hard disk.
        default: null
        type: bool

   state   Indicates desired state of the disk.
           `state=present' can be used to create, replace disk or
           update options in existing disk. It will create missing
           disk or update options in existing one by default. See the
           `create' parameter description to control behavior of this
           option.
           Some updates on options (like `cache') are not being
           applied instantly and require VM restart.
           Use `state=detached' to detach existing disk from VM but do
           not remove it entirely. When `state=detached' and disk is
           `unused[n]' it will be left in same state (not removed).
           `state=moved' may be used to change backing storage for the
           disk in bounds of the same VM or to send the disk to
           another VM (using the same backing storage).
           `state=resized' intended to change the disk size. As of
           Proxmox 7.2 you can only increase the disk size because
           shrinking disks is not supported by the PVE API and has to
           be done manually.
           To entirely remove the disk from backing storage use
           `state=absent'.
        choices: [present, resized, detached, moved, absent]
        default: present
        type: str

   storage  The drive's backing storage.
            Used only when `state' is `present'.
        default: null
        type: str

   target_disk  The config key the disk will be moved to on the target
                VM (for example, `ide0' or `scsi1').
                Default is the source disk key.
                Used only when `state=moved'.
        default: null
        type: str

   target_storage  Move the disk to this storage when `state=moved'.
                   You can move between storages only in scope of one
                   VM.
                   Mutually exclusive with `target_vmid'.
                   Consider increasing `timeout' in case of large disk
                   images or slow storage backend.
        default: null
        type: str

   target_vmid  The (unique) ID of the VM where disk will be placed
                when `state=moved'.
                You can move disk between VMs only when the same
                storage is used.
                Mutually exclusive with `target_vmid'.
        default: null
        type: int

   timeout  Timeout in seconds to wait for slow operations such as
            importing disk or moving disk between storages.
            Used only when `state' is `present' or `moved'.
        default: 600
        type: int

   trans   Force disk geometry bios translation mode.
        choices: [auto, lba, none]
        default: null
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vmid    The unique ID of the VM.
           You can specify either `vmid' or `name' or both of them.
        default: null
        type: int

   werror  Write error action.
        choices: [enospc, ignore, report, stop]
        default: null
        type: str

   wwn     The drive's worldwide name, encoded as 16 bytes hex string,
           prefixed by `0x'.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full
        version_added: 9.0.0
        version_added_collection: community.general

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Castor Sky (@castorsky) <csky57@gmail.com>

[1mEXAMPLES:[0m
- name: Create new disk in VM (do not rewrite in case it exists already)
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_token_id: token1
    api_token_secret: some-token-data
    name: vm-name
    disk: scsi3
    backup: true
    cache: none
    storage: local-zfs
    size: 5
    state: present

- name: Create new disk in VM (force rewrite in case it exists already)
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_token_id: token1
    api_token_secret: some-token-data
    vmid: 101
    disk: scsi3
    format: qcow2
    storage: local
    size: 16
    create: forced
    state: present

- name: Update existing disk
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_token_id: token1
    api_token_secret: some-token-data
    vmid: 101
    disk: ide0
    backup: false
    ro: true
    aio: native
    state: present

- name: Grow existing disk
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_token_id: token1
    api_token_secret: some-token-data
    vmid: 101
    disk: sata4
    size: +5G
    state: resized

- name: Detach disk (leave it unused)
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_token_id: token1
    api_token_secret: some-token-data
    name: vm-name
    disk: virtio0
    state: detached

- name: Move disk to another storage
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_password: secret
    vmid: 101
    disk: scsi7
    target_storage: local
    format: qcow2
    state: moved

- name: Move disk from one VM to another
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_token_id: token1
    api_token_secret: some-token-data
    vmid: 101
    disk: scsi7
    target_vmid: 201
    state: moved

- name: Remove disk permanently
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_password: secret
    vmid: 101
    disk: scsi4
    state: absent

- name: Mount ISO image on CD-ROM (create drive if missing)
  community.general.proxmox_disk:
    api_host: node1
    api_user: root@pam
    api_token_id: token1
    api_token_secret: some-token-data
    vmid: 101
    disk: ide2
    media: cdrom
    iso_image: local:iso/favorite_distro_amd64.iso
    state: present

[1mRETURN VALUES:[0m

   msg     A short message on what the module did.
        returned: always
        sample: Disk scsi3 created in VM 101
        type: str

   vmid    The VM vmid.
        returned: success
        sample: 101
        type: int

