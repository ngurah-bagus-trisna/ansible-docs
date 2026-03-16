> MODULE [1mcommunity.general.proxmox_kvm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_kvm.py)

  Allows you to create/delete/stop Qemu(KVM) Virtual Machines in
  Proxmox VE cluster.
  Since community.general 4.0.0 on, there are no more default values.

[1mOPTIONS[0m (red indicates it is required):

   acpi    Specify if ACPI should be enabled/disabled.
        default: null
        type: bool

   agent   Specify if the QEMU Guest Agent should be enabled/disabled.
           Since community.general 5.5.0, this can also be a string
           instead of a boolean. This allows to specify values such as
           `enabled=1,fstrim_cloned_disks=1'.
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

   archive  Specify a path to an archive to restore (instead of
            creating or cloning a VM).
        default: null
        type: str

   args    Pass arbitrary arguments to kvm.
           This option is for experts only!
        default: null
        type: str

   autostart  Specify if the VM should be automatically restarted
              after crash (currently ignored in PVE API).
        default: null
        type: bool

   balloon  Specify the amount of RAM for the VM in MB.
            Using zero disables the balloon driver.
        default: null
        type: int

   bios    Specify the BIOS implementation.
        choices: [seabios, ovmf]
        default: null
        type: str

   boot    Specify the boot order -> boot on floppy `a', hard disk
           `c', CD-ROM `d', or network `n'.
           For newer versions of Proxmox VE, use a boot order like
           `order=scsi0;net0;hostpci0'.
           You can combine to set order.
        default: null
        type: str

   bootdisk  Enable booting from specified disk. Format
             `(ide|sata|scsi|virtio)\d+'.
        default: null
        type: str

   cicustom  Cloud-init: Specify custom files to replace the
             automatically generated ones at start.
        default: null
        type: str

   cipassword  Cloud-init: password of default user to create.
        default: null
        type: str

   citype  Cloud-init: Specifies the cloud-init configuration format.
           The default depends on the configured operating system type
           (`ostype').
           We use the `nocloud' format for Linux, and `configdrive2'
           for Windows.
        choices: [nocloud, configdrive2]
        default: null
        type: str

   ciupgrade  Cloud-init: do an automatic package upgrade after the
              first boot.
        default: null
        type: bool

   ciuser  Cloud-init: username of default user to create.
        default: null
        type: str

   clone   Name of VM to be cloned. If `vmid' is set, `clone' can take
           an arbitrary value but is required for initiating the
           clone.
        default: null
        type: str

   cores   Specify number of cores per socket.
        default: null
        type: int

   cpu     Specify emulated CPU type.
        default: null
        type: str

   cpulimit  Specify if CPU usage will be limited. Value `0' indicates
             no CPU limit.
             If the computer has 2 CPUs, it has total of '2' CPU time.
        default: null
        type: int

   cpuunits  Specify CPU weight for a VM.
             You can disable fair-scheduler configuration by setting
             this to `0'.
        default: null
        type: int

   delete  Specify a list of settings you want to delete.
        default: null
        type: str

   description  Specify the description for the VM. Only used on the
                configuration web interface.
                This is saved as comment inside the configuration
                file.
        default: null
        type: str

   digest  Specify if to prevent changes if current configuration file
           has different SHA1 digest.
           This can be used to prevent concurrent modifications.
        default: null
        type: str

   efidisk0  Specify a hash/dictionary of EFI disk options.
             Requires `bios=ovmf' to be set to be able to use it.
        default: null
        type: dict
        suboptions:

           efitype  `efitype' indicates the size of the EFI disk.
                    `2m' will allow for a 2MB EFI disk, which will be
                    enough to persist boot order and new boot entries.
                    `4m' will allow for a 4MB EFI disk, which will
                    additionally allow to store EFI keys in order to
                    enable Secure Boot.
          choices: [2m, 4m]
          default: null
          type: str

           format  `format' is the drive's backing file's data format.
                   Please refer to the Proxmox VE Administrator Guide,
                   section Proxmox VE Storage (see
                   https://pve.proxmox.com/pve-docs/chapter-pvesm.html
                   for the latest version, tables 3 to 14) to find out
                   format supported by the provided storage backend.
          default: null
          type: str

           pre_enrolled_keys  `pre_enrolled_keys' indicates whether
                              EFI keys for Secure Boot should be
                              enrolled `1' in the VM firmware upon
                              creation or not (0).
                              If set to `1', Secure Boot will also be
                              enabled by default when the VM is
                              created.
          default: null
          type: bool

           storage  `storage' is the storage identifier where to
                    create the disk.
          default: null
          type: str

   force   Allow to force stop VM.
           Can be used with states `stopped', `restarted', and
           `absent'.
           Requires parameter `archive'.
        default: null
        type: bool

   format  Target drive's backing file's data format.
           Used only with clone.
           Use `format=unspecified' and `full=false' for a linked
           clone.
           Please refer to the Proxmox VE Administrator Guide, section
           Proxmox VE Storage (see
           https://pve.proxmox.com/pve-docs/chapter-pvesm.html for the
           latest version, tables 3 to 14) to find out format
           supported by the provided storage backend.
           Not specifying this option is equivalent to setting it to
           `unspecified'.
        choices: [cloop, cow, qcow, qcow2, qed, raw, vmdk, unspecified]
        default: null
        type: str

   freeze  Specify if PVE should freeze CPU at startup (use 'c'
           monitor command to start execution).
        default: null
        type: bool

   full    Create a full copy of all disk. This is always done when
           you clone a normal VM.
           For VM templates, we try to create a linked clone by
           default.
           Used only with clone.
        default: true
        type: bool

   hookscript  Script that will be executed during various steps in
               the containers lifetime.
        default: null
        type: str

   hostpci  Specify a hash/dictionary of map host pci devices into
            guest. `hostpci='{"key":"value", "key":"value"}''.
            Keys allowed are - `hostpci[n]' where 0 ≤ n ≤ N.
            Values allowed are -
            `"host="HOSTPCIID[;HOSTPCIID2...]",pcie="1|0",rombar="1|0",x-vga="1|0""'.
            The `host' parameter is Host PCI device pass through.
            HOSTPCIID syntax is `bus:dev.func' (hexadecimal numbers).
            `pcie=boolean' `default=0' Choose the PCI-express bus
            (needs the q35 machine model).
            `rombar=boolean' `default=1' Specify whether or not the
            device's ROM will be visible in the guest's memory map.
            `x-vga=boolean' `default=0' Enable vfio-vga device
            support.
            /!\ This option allows direct access to host hardware. So
            it is no longer possible to migrate such machines - use
            with special care.
        default: null
        type: dict

   hotplug  Selectively enable hotplug features.
            This is a comma separated list of hotplug features
            `network', `disk', `cpu', `memory', and `usb'.
            Value 0 disables hotplug completely and value 1 is an
            alias for the default `network,disk,usb'.
        default: null
        type: str

   hugepages  Enable/disable hugepages memory.
        choices: [any, '2', '1024']
        default: null
        type: str

   ide     A hash/dictionary of volume used as IDE hard disk or
           CD-ROM. `ide='{"key":"value", "key":"value"}''.
           Keys allowed are - `ide[n]' where 0 ≤ n ≤ 3.
           Values allowed are - `"storage:size,format=value"'.
           `storage' is the storage identifier where to create the
           disk.
           `size' is the size of the disk in GB.
           `format' is the drive's backing file's data format.
           `qcow2|raw|subvol'. Please refer to the Proxmox VE
           Administrator Guide, section Proxmox VE Storage (see
           https://pve.proxmox.com/pve-docs/chapter-pvesm.html for the
           latest version, tables 3 to 14) to find out format
           supported by the provided storage backend.
        default: null
        type: dict

   ipconfig  Cloud-init: Set the IP configuration.
             A hash/dictionary of network IP configurations.
             `ipconfig='{"key":"value", "key":"value"}''.
             Keys allowed are - `ipconfig[n]' where 0 ≤ n ≤ network
             interfaces.
             Values allowed are - `"[gw=<GatewayIPv4>]
             [,gw6=<GatewayIPv6>] [,ip=<IPv4Format/CIDR>]
             [,ip6=<IPv6Format/CIDR>]"'.
             Cloud-init: Specify IP addresses and gateways for the
             corresponding interface.
             IP addresses use CIDR notation, gateways are optional but
             they should be in the same subnet of specified IP
             address.
             The special string `dhcp' can be used for IP addresses to
             use DHCP, in which case no explicit gateway should be
             provided.
             For IPv6 the special string `auto' can be used to use
             stateless autoconfiguration.
             If cloud-init is enabled and neither an IPv4 nor an IPv6
             address is specified, it defaults to using dhcp on IPv4.
        default: null
        type: dict

   keyboard  Sets the keyboard layout for VNC server.
        default: null
        type: str

   kvm     Enable/disable KVM hardware virtualization.
        default: null
        type: bool

   localtime  Sets the real time clock to local time.
              This is enabled by default if ostype indicates a
              Microsoft OS.
        default: null
        type: bool

   lock    Lock/unlock the VM.
        choices: [migrate, backup, snapshot, rollback]
        default: null
        type: str

   machine  Specifies the Qemu machine type.
            Type =>
            `(pc|pc(-i440fx)?-\d+\.\d+(\.pxe)?|q35|pc-q35-\d+\.\d+(\.pxe)?)'.
        default: null
        type: str

   memory  Memory size in MB for instance.
        default: null
        type: int

   migrate  Migrate the VM to `node' if it is on another node.
        default: false
        type: bool

   migrate_downtime  Sets maximum tolerated downtime (in seconds) for
                     migrations.
        default: null
        type: int

   migrate_speed  Sets maximum speed (in MB/s) for migrations.
                  A value of 0 is no limit.
        default: null
        type: int

   name    Specifies the VM name. Name could be non-unique across the
           cluster.
           Required only for `state=present'.
           With `state=present' if `vmid' not provided and VM with
           name exists in the cluster then no changes will be made.
        default: null
        type: str

   nameservers  Cloud-init: DNS server IP address(es).
                If unset, PVE host settings are used.
        default: null
        elements: str
        type: list

   net     A hash/dictionary of network interfaces for the VM.
           `net='{"key":"value", "key":"value"}''.
           Keys allowed are - `net[n]' where 0 ≤ n ≤ N.
           Values allowed are -
           `"model="XX:XX:XX:XX:XX:XX",bridge="value",rate="value",tag="value",firewall="1|0",trunks="vlanid""'.
           Model is one of `e1000 e1000-82540em e1000-82544gc
           e1000-82545em i82551 i82557b i82559er ne2k_isa ne2k_pci
           pcnet rtl8139 virtio vmxnet3'.
           `XX:XX:XX:XX:XX:XX' should be an unique MAC address. This
           is automatically generated if not specified.
           The `bridge' parameter can be used to automatically add the
           interface to a bridge device. The Proxmox VE standard
           bridge is called 'vmbr0'.
           Option `rate' is used to limit traffic bandwidth from and
           to this interface. It is specified as floating point
           number, unit is 'Megabytes per second'.
           If you specify no bridge, we create a kvm 'user' (NATed)
           network device, which provides DHCP and DNS services.
        default: null
        type: dict

   newid   VMID for the clone. Used only with clone.
           If newid is not set, the next available VM ID will be
           fetched from ProxmoxAPI.
        default: null
        type: int

   node    Proxmox VE node on which to operate.
           Only required for `state=present'.
           For every other states it will be autodiscovered.
        default: null
        type: str

   numa    A hash/dictionaries of NUMA topology.
           `numa='{"key":"value", "key":"value"}''.
           Keys allowed are - `numa[n]' where 0 ≤ n ≤ N.
           Values allowed are -
           `"cpu="<id[-id];...>",hostnodes="<id[-id];...>",memory="number",policy="(bind|interleave|preferred'"").
           `cpus' CPUs accessing this NUMA node.
           `hostnodes' Host NUMA nodes to use.
           `memory' Amount of memory this NUMA node provides.
           `policy' NUMA allocation policy.
        default: null
        type: dict

   numa_enabled  Enables NUMA.
        default: null
        type: bool

   onboot  Specifies whether a VM will be started during system
           bootup.
        default: null
        type: bool

   ostype  Specifies guest operating system. This is used to enable
           special optimization/features for specific operating
           systems.
           The l26 is Linux 2.6/3.X Kernel.
        choices: [other, wxp, w2k, w2k3, w2k8, wvista, win7, win8, win10, win11, l24, l26, solaris]
        default: null
        type: str

   parallel  A hash/dictionary of map host parallel devices.
             `parallel='{"key":"value", "key":"value"}''.
             Keys allowed are - (parallel[n]) where 0 ≤ n ≤ 2.
             Values allowed are - `"/dev/parport\d+|/dev/usb/lp\d+"'.
        default: null
        type: dict

   pool    Add the new VM to the specified pool.
        default: null
        type: str

   protection  Enable/disable the protection flag of the VM. This will
               enable/disable the remove VM and remove disk
               operations.
        default: null
        type: bool

   reboot  Allow reboot. If set to `true', the VM exit on reboot.
        default: null
        type: bool

   revert  Revert a pending change.
        default: null
        type: str

   sata    A hash/dictionary of volume used as sata hard disk or
           CD-ROM. `sata='{"key":"value", "key":"value"}''.
           Keys allowed are - `sata[n]' where 0 ≤ n ≤ 5.
           Values allowed are - `"storage:size,format=value"'.
           `storage' is the storage identifier where to create the
           disk.
           `size' is the size of the disk in GB.
           `format' is the drive's backing file's data format.
           `qcow2|raw|subvol'. Please refer to the Proxmox VE
           Administrator Guide, section Proxmox VE Storage (see
           https://pve.proxmox.com/pve-docs/chapter-pvesm.html for the
           latest version, tables 3 to 14) to find out format
           supported by the provided storage backend.
        default: null
        type: dict

   scsi    A hash/dictionary of volume used as SCSI hard disk or
           CD-ROM. `scsi='{"key":"value", "key":"value"}''.
           Keys allowed are - `scsi[n]' where 0 ≤ n ≤ 13.
           Values allowed are - `"storage:size,format=value"'.
           `storage' is the storage identifier where to create the
           disk.
           `size' is the size of the disk in GB.
           `format' is the drive's backing file's data format.
           `qcow2|raw|subvol'. Please refer to the Proxmox VE
           Administrator Guide, section Proxmox VE Storage (see
           https://pve.proxmox.com/pve-docs/chapter-pvesm.html for the
           latest version, tables 3 to 14) to find out format
           supported by the provided storage backend.
        default: null
        type: dict

   scsihw  Specifies the SCSI controller model.
        choices: [lsi, lsi53c810, virtio-scsi-pci, virtio-scsi-single, megasas, pvscsi]
        default: null
        type: str

   searchdomains  Cloud-init: Sets DNS search domain(s).
                  If unset, PVE host settings are used.
        default: null
        elements: str
        type: list

   serial  A hash/dictionary of serial device to create inside the VM.
           `'{"key":"value", "key":"value"}''.
           Keys allowed are - serial[n](str; required) where 0 ≤ n ≤
           3.
           Values allowed are - `(/dev/.+|socket)'.
           /!\ If you pass through a host serial device, it is no
           longer possible to migrate such machines - use with special
           care.
        default: null
        type: dict

   shares  Rets amount of memory shares for auto-ballooning. (0 -
           50000).
           The larger the number is, the more memory this VM gets.
           The number is relative to weights of all other running VMs.
           Using 0 disables auto-ballooning, this means no limit.
        default: null
        type: int

   skiplock  Ignore locks.
             Only root is allowed to use this option.
        default: null
        type: bool

   smbios  Specifies SMBIOS type 1 fields.
           Comma separated, Base64 encoded (optional) SMBIOS
           properties:.
           `[base64=<1|0>] [,family=<Base64 encoded string>]'.
           `[,manufacturer=<Base64 encoded string>]'.
           `[,product=<Base64 encoded string>]'.
           `[,serial=<Base64 encoded string>]'.
           `[,sku=<Base64 encoded string>]'.
           `[,uuid=<UUID>]'.
           `[,version=<Base64 encoded string>]'.
        default: null
        type: str

   snapname  The name of the snapshot. Used only with clone.
        default: null
        type: str

   sockets  Sets the number of CPU sockets. (1 - N).
        default: null
        type: int

   sshkeys  Cloud-init: SSH key to assign to the default user. NOT
            TESTED with multiple keys but a multi-line value should
            work.
        default: null
        type: str

   startdate  Sets the initial date of the real time clock.
              Valid format for date are `'now'' or
              `'2016-09-25T16:01:21'' or `'2016-09-25''.
        default: null
        type: str

   startup  Startup and shutdown behavior. `[[order=]\d+] [,up=\d+]
            [,down=\d+]'.
            Order is a non-negative number defining the general
            startup order.
            Shutdown in done with reverse ordering.
        default: null
        type: str

   state   Indicates desired state of the instance.
           If `current', the current state of the VM will be fetched.
           You can access it with `results.status'.
           `template' was added in community.general 8.1.0.
           `paused' and `hibernated' were added in community.general
           10.4.0.
        choices: [present, started, absent, stopped, restarted, current, template, paused, hibernated]
        default: present
        type: str

   storage  Target storage for full clone.
        default: null
        type: str

   tablet  Enables/disables the USB tablet device.
        default: null
        type: bool

   tags    List of tags to apply to the VM instance.
           Tags must start with `[a-z0-9_]' followed by zero or more
           of the following characters `[a-z0-9_-+.]'.
           Tags are only available in Proxmox 6+.
        default: null
        elements: str
        type: list

   target  Target node. Only allowed if the original VM is on shared
           storage.
           Used only with clone.
        default: null
        type: str

   tdf     Enables/disables time drift fix.
        default: null
        type: bool

   template  Enables/disables the template.
        default: null
        type: bool

   timeout  Timeout for operations.
            When used with `state=stopped' the option sets a graceful
            timeout for VM stop after which a VM will be forcefully
            stopped.
        default: 30
        type: int

   tpmstate0  A hash/dictionary of options for the Trusted Platform
              Module disk.
              A TPM state disk is required for Windows 11
              installations.
        default: null
        type: dict
        suboptions:

           [1mstorage[0m  `tpmstate0.storage' is the storage identifier
                    where to create the disk.
          type: str

           version  The TPM version to use.
          choices: ['1.2', '2.0']
          default: '2.0'
          type: str

   update  If `true', the VM will be updated with new value.
           Because of the operations of the API and security reasons,
           I have disabled the update of the following parameters
           `net', `virtio', `ide', `sata', `scsi'. Per example
           updating `net' update the MAC address and `virtio' create
           always new disk... This security feature can be disabled by
           setting the `update_unsafe' to `true'.
           Update of `pool' is disabled. It needs an additional API
           endpoint not covered by this module.
        default: false
        type: bool

   update_unsafe  If `true', do not enforce limitations on parameters
                  `net', `virtio', `ide', `sata', `scsi', `efidisk0',
                  and `tpmstate0'. Use this option with caution
                  because an improper configuration might result in a
                  permanent loss of data (for example disk recreated).
        default: false
        type: bool

   usb     A hash/dictionary of USB devices for the VM.
           `usb='{"key":"value", "key":"value"}''.
           Keys allowed are - `usb[n]' where 0 ≤ n ≤ N.
           Values allowed are -
           `host="value|spice",mapping="value",usb3="1|0"'.
           Host is either `spice' or the USB id/port.
           Option `mapping' is the mapped USB device name.
           Option `usb3' enables USB 3 support.
        default: null
        type: dict

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vcpus   Sets number of hotplugged vcpus.
        default: null
        type: int

   vga     Select VGA type. If you want to use high resolution modes
           (>= 1280x1024x16) then you should use option `std' or
           `vmware'.
        choices: [std, cirrus, vmware, qxl, serial0, serial1, serial2, serial3, qxl2, qxl3, qxl4]
        default: null
        type: str

   virtio  A hash/dictionary of volume used as VIRTIO hard disk.
           `virtio='{"key":"value", "key":"value"}''.
           Keys allowed are - `virtio[n]' where 0 ≤ n ≤ 15.
           Values allowed are - `storage:size,format=value'.
           `storage' is the storage identifier where to create the
           disk.
           `size' is the size of the disk in GB.
           `format' is the drive's backing file's data format.
           `qcow2|raw|subvol'. Please refer to the Proxmox VE
           Administrator Guide, section Proxmox VE Storage (see
           https://pve.proxmox.com/pve-docs/chapter-pvesm.html for the
           latest version, tables 3 to 14) to find out format
           supported by the provided storage backend.
        default: null
        type: dict

   vmid    Specifies the instance ID.
           If not set the next available ID will be fetched from
           ProxmoxAPI.
        default: null
        type: int

   watchdog  Creates a virtual hardware watchdog device.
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

[1mSEE ALSO:[0m
      * Module community.general.proxmox_vm_info

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Abdoul Bah (@helldorado) <bahabdoul at gmail.com>

[1mEXAMPLES:[0m
- name: Create new VM with minimal options
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf

- name: Create a VM from archive (backup)
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    archive: backup-storage:backup/vm/140/2023-03-08T06:41:23Z
    name: spynal

- name: Create new VM with minimal options and given vmid
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    vmid: 100

- name: Create new VM with two network interface options
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    net:
      net0: 'virtio,bridge=vmbr1,rate=200'
      net1: 'e1000,bridge=vmbr2'

- name: Create new VM with one network interface, three virto hard disk, 4 cores, and 2 vcpus
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    net:
      net0: 'virtio,bridge=vmbr1,rate=200'
    virtio:
      virtio0: 'VMs_LVM:10'
      virtio1: 'VMs:2,format=qcow2'
      virtio2: 'VMs:5,format=raw'
    cores: 4
    vcpus: 2

- name: Create VM with 1 10GB SATA disk and an EFI disk, with Secure Boot disabled by default
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    sata:
      sata0: 'VMs_LVM:10,format=raw'
    bios: ovmf
    efidisk0:
      storage: VMs_LVM_thin
      format: raw
      efitype: 4m
      pre_enrolled_keys: false

- name: Create VM with 1 10GB SATA disk and an EFI disk, with Secure Boot enabled by default
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    sata:
      sata0: 'VMs_LVM:10,format=raw'
    bios: ovmf
    efidisk0:
      storage: VMs_LVM
      format: raw
      efitype: 4m
      pre_enrolled_keys: 1

- name: >
    Clone VM with only source VM name.
    The VM source is spynal.
    The target VM name is zavala
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    clone: spynal
    name: zavala
    node: sabrewulf
    storage: VMs
    format: qcow2
    timeout: 500

- name: >
    Create linked clone VM with only source VM name.
    The VM source is spynal.
    The target VM name is zavala
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    clone: spynal
    name: zavala
    node: sabrewulf
    storage: VMs
    full: false
    format: unspecified
    timeout: 500

- name: Clone VM with source vmid and target newid and raw format
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    clone: arbitrary_name
    vmid: 108
    newid: 152
    name: zavala
    node: sabrewulf
    storage: LVM_STO
    format: raw
    timeout: 300

- name: Create new VM and lock it for snapshot
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    lock: snapshot

- name: Create new VM and set protection to disable the remove VM and remove disk operations
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    protection: true

- name: Create new VM using cloud-init with a username and password
  community.general.proxmox_kvm:
    node: sabrewulf
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    ide:
      ide2: 'local:cloudinit,format=qcow2'
    ciuser: mylinuxuser
    cipassword: supersecret
    searchdomains: 'mydomain.internal'
    nameservers: 1.1.1.1
    net:
      net0: 'virtio,bridge=vmbr1,tag=77'
    ipconfig:
      ipconfig0: 'ip=192.168.1.1/24,gw=192.168.1.1'

- name: Create new VM using Cloud-Init with an ssh key
  community.general.proxmox_kvm:
    node: sabrewulf
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    ide:
      ide2: 'local:cloudinit,format=qcow2'
    sshkeys: 'ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAILJkVm98B71lD5XHfihwcYHE9TVpsJmK1vR1JcaU82L+'
    searchdomains: 'mydomain.internal'
    nameservers:
      - '1.1.1.1'
      - '8.8.8.8'
    net:
      net0: 'virtio,bridge=vmbr1,tag=77'
    ipconfig:
      ipconfig0: 'ip=192.168.1.1/24'

- name: Start VM
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: started

- name: Stop VM
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: stopped

- name: Stop VM with force
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: stopped
    force: true

- name: Restart VM
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: restarted

- name: Convert VM to template
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: template

- name: Convert VM to template (stop VM if running)
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: template
    force: true

- name: Remove VM
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: absent

- name: Get VM current state
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    state: current

- name: Update VM configuration
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    cores: 8
    memory: 16384
    update: true

- name: Update VM configuration (incl. unsafe options)
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    cores: 8
    memory: 16384
    net:
      net0: virtio,bridge=vmbr1
    update: true
    update_unsafe: true

- name: Delete QEMU parameters
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    delete: 'args,template,cpulimit'

- name: Revert a pending change
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf
    revert: 'template,cpulimit'

- name: Migrate VM on second node
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    name: spynal
    node: sabrewulf-2
    migrate: true

- name: Add hookscript to existing VM
  community.general.proxmox_kvm:
    api_user: root@pam
    api_password: secret
    api_host: helldorado
    vmid: 999
    node: sabrewulf
    hookscript: local:snippets/hookscript.pl
    update: true

[1mRETURN VALUES:[0m

   msg     A short message.
        returned: always
        sample: VM kropta with vmid = 110 is running
        type: str

   status  The current virtual machine status.
        returned: success, not clone, not absent, not update
        sample: running
        type: str

   vmid    The VM vmid.
        returned: success
        sample: 115
        type: int

