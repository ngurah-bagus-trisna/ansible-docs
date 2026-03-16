> MODULE [1mcommunity.general.vmadm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vmadm.py)

  Manage SmartOS virtual machines through vmadm(1M).

[1mOPTIONS[0m (red indicates it is required):

   archive_on_delete  When enabled, the zone dataset is mounted on
                      `/zones/archive' upon removal.
        default: null
        type: bool

   autoboot  Whether or not a VM is booted when the system is
             rebooted.
        default: null
        type: bool

   boot    Set the boot order for KVM VMs.
        default: null
        type: str

   brand   Type of virtual machine. The `bhyve' option was added in
           community.general 0.2.0.
        choices: [joyent, joyent-minimal, lx, kvm, bhyve]
        default: joyent
        type: str

   cpu_cap  Sets a limit on the amount of CPU time that can be used by
            a VM. Use `0' for no cap.
        default: null
        type: int

   cpu_shares  Sets a limit on the number of fair share scheduler
               (FSS) CPU shares for a VM. This limit is relative to
               all other VMs on the system.
        default: null
        type: int

   cpu_type  Control the type of virtual CPU exposed to KVM VMs.
        choices: [qemu64, host]
        default: qemu64
        type: str

   customer_metadata  Metadata to be set and associated with this VM,
                      this contain customer modifiable keys.
        default: null
        type: dict

   delegate_dataset  Whether to delegate a ZFS dataset to an OS VM.
        default: null
        type: bool

   disk_driver  Default value for a virtual disk model for KVM guests.
        default: null
        type: str

   disks   A list of disks to add, valid properties are documented in
           vmadm(1M).
        default: null
        elements: dict
        type: list

   dns_domain  Domain value for `/etc/hosts'.
        default: null
        type: str

   docker  Docker images need this flag enabled along with the `brand'
           set to `lx'.
        default: null
        type: bool

   filesystems  Mount additional filesystems into an OS VM.
        default: null
        elements: dict
        type: list

   firewall_enabled  Enables the firewall, allowing fwadm(1M) rules to
                     be applied.
        default: null
        type: bool

   force   Force a particular action (in other words, stop or delete a
           VM).
        default: null
        type: bool

   fs_allowed  Comma separated list of filesystem types this zone is
               allowed to mount.
        default: null
        type: str

   hostname  Zone/VM hostname.
        default: null
        type: str

   image_uuid  Image UUID.
        default: null
        type: str

   indestructible_delegated  Adds an `@indestructible' snapshot to
                             delegated datasets.
        default: null
        type: bool

   indestructible_zoneroot  Adds an `@indestructible' snapshot to
                            zoneroot.
        default: null
        type: bool

   internal_metadata  Metadata to be set and associated with this VM,
                      this contains operator generated keys.
        default: null
        type: dict

   internal_metadata_namespace  List of namespaces to be set as
                                `internal_metadata-only'; these
                                namespaces come from
                                `internal_metadata' rather than
                                `customer_metadata'.
        default: null
        type: str

   kernel_version  Kernel version to emulate for LX VMs.
        default: null
        type: str

   limit_priv  Set (comma separated) list of privileges the zone is
               allowed to use.
        default: null
        type: str

   maintain_resolvers  Resolvers in `/etc/resolv.conf' are updated
                       when updating the `resolvers' property.
        default: null
        type: bool

   max_locked_memory  Total amount of memory (in MiBs) on the host
                      that can be locked by this VM.
        default: null
        type: int

   max_lwps  Maximum number of lightweight processes this VM is
             allowed to have running.
        default: null
        type: int

   max_physical_memory  Maximum amount of memory (in MiBs) on the host
                        that the VM is allowed to use.
        default: null
        type: int

   max_swap  Maximum amount of virtual memory (in MiBs) the VM is
             allowed to use.
        default: null
        type: int

   mdata_exec_timeout  Timeout in seconds (or 0 to disable) for the
                       `svc:/smartdc/mdata:execute' service that runs
                       user-scripts in the zone.
        default: null
        type: int

   name    Name of the VM. vmadm(1M) uses this as an optional name.
        aliases: [alias]
        default: null
        type: str

   nic_driver  Default value for a virtual NIC model for KVM guests.
        default: null
        type: str

   nics    A list of nics to add, valid properties are documented in
           vmadm(1M).
        default: null
        elements: dict
        type: list

   nowait  Consider the provisioning complete when the VM first
           starts, rather than when the VM has rebooted.
        default: null
        type: bool

   qemu_extra_opts  Additional qemu cmdline arguments for KVM guests.
        default: null
        type: str

   qemu_opts  Additional qemu arguments for KVM guests. This
              overwrites the default arguments provided by vmadm(1M)
              and should only be used for debugging.
        default: null
        type: str

   quota   Quota on zone filesystems (in MiBs).
        default: null
        type: int

   ram     Amount of virtual RAM for a KVM guest (in MiBs).
        default: null
        type: int

   resolvers  List of resolvers to be put into `/etc/resolv.conf'.
        default: null
        elements: str
        type: list

   routes  Dictionary that maps destinations to gateways, these are
           set as static routes in the VM.
        default: null
        type: dict

   spice_opts  Addition options for SPICE-enabled KVM VMs.
        default: null
        type: str

   spice_password  Password required to connect to SPICE. By default
                   no password is set. Please note this can be read
                   from the Global Zone.
        default: null
        type: str

   state   States for the VM to be in. Please note that `present',
           `stopped' and `restarted' operate on a VM that is currently
           provisioned. `present' means that the VM is created if it
           was absent, and that it is in a running state. `absent'
           shutdowns the zone before removing it. `stopped' means the
           zone is created if it does not exist already, before
           shutting it down.
        choices: [present, running, absent, deleted, stopped, created, restarted, rebooted]
        default: running
        type: str

   tmpfs   Amount of memory (in MiBs) that is available in the VM for
           the `/tmp' filesystem.
        default: null
        type: int

   uuid    UUID of the VM. Can either be a full UUID or `*' for all
           VMs.
        default: null
        type: str

   vcpus   Number of virtual CPUs for a KVM guest.
        default: null
        type: int

   vga     Specify VGA emulation used by KVM VMs.
        default: null
        type: str

   virtio_txburst  Number of packets that can be sent in a single
                   flush of the tx queue of virtio NICs.
        default: null
        type: int

   virtio_txtimer  Timeout (in nanoseconds) for the TX timer of virtio
                   NICs.
        default: null
        type: int

   vnc_password  Password required to connect to VNC. By default no
                 password is set. Please note this can be read from
                 the Global Zone.
        default: null
        type: str

   vnc_port  TCP port to listen of the VNC server. Or set `0' for
             random, or `-1' to disable.
        default: null
        type: int

   zfs_data_compression  Specifies compression algorithm used for this
                         VMs data dataset. This option only has effect
                         on delegated datasets.
        default: null
        type: str

   zfs_data_recsize  Suggested block size (power of 2) for files in
                     the delegated dataset's filesystem.
        default: null
        type: int

   zfs_filesystem_limit  Maximum number of filesystems the VM can
                         have.
        default: null
        type: int

   zfs_io_priority  IO throttle priority value relative to other VMs.
        default: null
        type: int

   zfs_root_compression  Specifies compression algorithm used for this
                         VMs root dataset. This option only has effect
                         on the zoneroot dataset.
        default: null
        type: str

   zfs_root_recsize  Suggested block size (power of 2) for files in
                     the zoneroot dataset's filesystem.
        default: null
        type: int

   zfs_snapshot_limit  Number of snapshots the VM can have.
        default: null
        type: int

   zpool   ZFS pool the VM's zone dataset is created in.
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

[1mAUTHOR[0m: Jasper Lievisse Adriaanse (@jasperla)

[1mEXAMPLES:[0m
- name: Create SmartOS zone
  community.general.vmadm:
    brand: joyent
    state: present
    alias: fw_zone
    image_uuid: 95f265b8-96b2-11e6-9597-972f3af4b6d5
    firewall_enabled: true
    indestructible_zoneroot: true
    nics:
      - nic_tag: admin
        ip: dhcp
        primary: true
    internal_metadata:
      root_pw: 'secret'
    quota: 1

- name: Delete a zone
  community.general.vmadm:
    alias: test_zone
    state: deleted

- name: Stop all zones
  community.general.vmadm:
    uuid: '*'
    state: stopped

[1mRETURN VALUES:[0m

   alias   Alias of the managed VM.
        returned: When addressing a VM by alias.
        sample: dns-zone
        type: str

   state   State of the target, after execution.
        returned: success
        sample: running
        type: str

   uuid    UUID of the managed VM.
        returned: always
        sample: b217ab0b-cf57-efd8-cd85-958d0b80be33
        type: str

