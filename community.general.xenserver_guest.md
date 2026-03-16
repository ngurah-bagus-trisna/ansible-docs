> MODULE [1mcommunity.general.xenserver_guest[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xenserver_guest.py)

  This module can be used to create new virtual machines from
  templates or other virtual machines, modify various virtual machine
  components like network and disk, rename a virtual machine and
  remove a virtual machine with associated components.

[1mOPTIONS[0m (red indicates it is required):

   cdrom   A CD-ROM configuration for the VM.
           All parameters are case sensitive.
        default: null
        type: dict
        suboptions:

           iso_name  The file name of an ISO image from one of the
                     XenServer ISO Libraries (implies
                     `cdrom.type=iso').
                     Required if `cdrom.type' is set to `iso'.
          default: null
          type: str

           type  The type of CD-ROM. When `none' the CD-ROM device is
                 present but empty.
          choices: [none, iso]
          default: null
          type: str

   custom_params  Define a list of custom VM params to set on VM.
                  Useful for advanced users familiar with managing VM
                  params through `xe' CLI.
                  A custom value object takes two fields
                  `custom_params[].key' and `custom_params[].value'
                  (see example below).
        default: null
        elements: dict
        type: list
        suboptions:

           [1mkey[0m  VM param name.
          type: str

           [1mvalue[0m  VM param value.
          type: raw

   disks   A list of disks to add to VM.
           All parameters are case sensitive.
           Removing or detaching existing disks of VM is not
           supported.
           New disks are required to have either a `disks[].size' or
           one of `disks[].size_[tb,gb,mb,kb,b]' parameters specified.
           VM needs to be shut down to reconfigure disk size.
        aliases: [disk]
        default: null
        elements: dict
        type: list
        suboptions:

           name  Disk name.
          aliases: [name_label]
          default: null
          type: str

           name_desc  Disk description.
          default: null
          type: str

           size  Disk size with unit. Unit must be: `b', `kb', `mb',
                 `gb', `tb'. VM needs to be shut down to reconfigure
                 this parameter.
                 If no unit is specified, size is assumed to be in
                 bytes.
          default: null
          type: str

           size_b  Disk size in bytes.
          default: null
          type: str

           size_gb  Disk size in gigabytes.
          default: null
          type: str

           size_kb  Disk size in kilobytes.
          default: null
          type: str

           size_mb  Disk size in megabytes.
          default: null
          type: str

           size_tb  Disk size in terabytes.
          default: null
          type: str

           sr  Storage Repository to create disk on. If not specified,
               it uses default SR. Cannot be used for moving disk to
               other SR.
          default: null
          type: str

           sr_uuid  UUID of a SR to create disk on. Use if SR name is
                    not unique.
          default: null
          type: str

   folder  Destination folder for VM.
           This parameter is case sensitive.
           Example: `folder=/folder1/folder2'.
        default: null
        type: str

   force   Ignore warnings and complete the actions.
           This parameter is useful for removing VM in running state
           or reconfiguring VM params that require VM to be shut down.
        default: false
        type: bool

   hardware  Manage VM's hardware parameters. VM needs to be shut down
             to reconfigure these parameters.
        default: null
        type: dict
        suboptions:

           memory_mb  Amount of memory in MB.
          default: null
          type: int

           num_cpu_cores_per_socket  Number of Cores Per Socket.
                                     `hardware.num_cpus' has to be a
                                     multiple of
                                     `hardware.num_cpu_cores_per_socket'.
          default: null
          type: int

           num_cpus  Number of CPUs.
          default: null
          type: int

   home_server  Name of a XenServer host that is a Home Server for the
                VM.
                This parameter is case sensitive.
        default: null
        type: str

   hostname  The hostname or IP address of the XenServer host or
             XenServer pool master.
             If the value is not specified in the task, the value of
             environment variable `XENSERVER_HOST' will be used
             instead.
        aliases: [host, pool]
        default: localhost
        type: str

   is_template  Convert VM to template.
        default: false
        type: bool

   linked_clone  Whether to create a Linked Clone from the template,
                 existing VM or snapshot. If `false', it creates a
                 full copy.
                 This is equivalent to `Use storage-level fast disk
                 clone' option in XenCenter.
        default: false
        type: bool

   name    Name of the VM to work with.
           VMs running on XenServer do not necessarily have unique
           names. The module fails if multiple VMs with same name are
           found.
           In case of multiple VMs with same name, use `uuid' to
           uniquely specify VM to manage.
           This parameter is case sensitive.
        aliases: [name_label]
        default: null
        type: str

   name_desc  VM description.
        default: null
        type: str

   networks  A list of networks (in the order of the NICs).
             All parameters are case sensitive.
             Name is required for new NICs. Other parameters are
             optional in all cases.
        aliases: [network]
        default: null
        elements: dict
        type: list
        suboptions:

           gateway  Static IPv4 gateway.
          default: null
          type: str

           gateway6  Static IPv6 gateway.
          default: null
          type: str

           ip  Static IPv4 address (implies `networks[].type=static').
               Can include prefix in format `<IPv4 address>/<prefix>'
               instead of using `netmask'.
          default: null
          type: str

           ip6  Static IPv6 address (implies
                `networks[].type6=static') with prefix in format
                `<IPv6 address>/<prefix>'.
          default: null
          type: str

           mac  Customize MAC address of the interface.
          default: null
          type: str

           name  Name of a XenServer network to attach the network
                 interface to.
          aliases: [name_label]
          default: null
          type: str

           netmask  Static IPv4 netmask required for `networks[].ip'
                    if prefix is not specified.
          default: null
          type: str

           type  Type of IPv4 assignment. Value `none' means whatever
                 is default for OS.
                 On some operating systems it could be DHCP configured
                 (for example Windows) or unconfigured interface (for
                 example Linux).
          choices: [none, dhcp, static]
          default: null
          type: str

           type6  Type of IPv6 assignment. Value `none' means whatever
                  is default for OS.
          choices: [none, dhcp, static]
          default: null
          type: str

   password  The password to use for connecting to XenServer.
             If the value is not specified in the task, the value of
             environment variable `XENSERVER_PASSWORD' will be used
             instead.
        aliases: [pass, pwd]
        default: null
        type: str

   state   Specify the state VM should be in.
           If `state' is set to `present' and VM exists, ensure the VM
           configuration conforms to given parameters.
           If `state' is set to `present' and VM does not exist, then
           VM is deployed with given parameters.
           If `state' is set to `absent' and VM exists, then VM is
           removed with its associated components.
           If `state' is set to `poweredon' and VM does not exist,
           then VM is deployed with given parameters and powered on
           automatically.
        choices: [present, absent, poweredon]
        default: present
        type: str

   state_change_timeout  By default, the module waits indefinitely for
                         VM to acquire an IP address if
                         `wait_for_ip_address=true'.
                         If this parameter is set to a positive value,
                         the module instead waits the specified number
                         of seconds for the state change.
                         In case of timeout, module generates an error
                         message.
        default: 0
        type: int

   template  Name of a template, an existing VM (must be shut down) or
             a snapshot that should be used to create VM.
             Templates/VMs/snapshots on XenServer do not necessarily
             have unique names. The module fails if multiple templates
             with same name are found.
             In case of multiple templates/VMs/snapshots with same
             name, use `template_uuid' to uniquely specify source
             template.
             If VM already exists, this setting is ignored.
             This parameter is case sensitive.
        aliases: [template_src]
        default: null
        type: str

   template_uuid  UUID of a template, an existing VM or a snapshot
                  that should be used to create VM.
                  It is required if template name is not unique.
        default: null
        type: str

   username  The username to use for connecting to XenServer.
             If the value is not specified in the task, the value of
             environment variable `XENSERVER_USER' will be used
             instead.
        aliases: [admin, user]
        default: root
        type: str

   uuid    UUID of the VM to manage if known. This is XenServer's
           unique identifier.
           It is required if name is not unique.
           Please note that a supplied UUID is ignored on VM creation,
           as XenServer creates the UUID internally.
        default: null
        type: str

   validate_certs  Allows connection when SSL certificates are not
                   valid. Set to `false' when certificates are not
                   trusted.
                   If the value is not specified in the task, the
                   value of environment variable
                   `XENSERVER_VALIDATE_CERTS' will be used instead.
        default: true
        type: bool

   wait_for_ip_address  Wait until XenServer detects an IP address for
                        the VM. If `state' is set to `absent', this
                        parameter is ignored.
                        This requires XenServer Tools to be
                        preinstalled on the VM to work properly.
        default: false
        type: bool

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
      * Minimal supported version of XenServer is 5.6.
      * Module was tested with XenServer 6.5, 7.1, 7.2, 7.6,
        Citrix Hypervisor 8.0, XCP-ng 7.6 and 8.0.
      * To acquire XenAPI Python library, just run `pip install
        XenAPI' on your Ansible Control Node. The library can
        also be found inside Citrix Hypervisor/XenServer SDK
        (downloadable from Citrix website). Copy the `XenAPI.py'
        file from the SDK to your Python site-packages on your
        Ansible Control Node to use it. Latest version of the
        library can also be acquired from GitHub:
        https://raw.githubusercontent.com/xapi-project/xen-api/master/scripts/examples/python/XenAPI/XenAPI.py.
      * If no scheme is specified in `hostname', module defaults
        to `http://' because `https://' is problematic in most
        setups. Make sure you are accessing XenServer host in
        trusted environment or use `https://' scheme explicitly.
      * To use `https://' scheme for `hostname' you have to
        either import host certificate to your OS certificate
        store or use `validate_certs=false' which requires
        XenAPI library from XenServer 7.2 SDK or newer and
        Python 2.7.9 or newer.
      * Network configuration inside a guest OS, by using
        parameters `networks[].type', `networks[].ip',
        `networks[].gateway' and so on, is supported on
        XenServer 7.0 or newer for Windows guests by using
        official XenServer Guest agent support for network
        configuration. The module tries to detect if such
        support is available and utilize it, else it uses a
        custom method of configuration using xenstore. Since
        XenServer Guest agent only support None and Static types
        of network configuration, where None means DHCP
        configured interface, `networks[].type' and
        `networks[].type6' values `none' and `dhcp' have same
        effect. More info here:
        https://web.archive.org/web/20180218110151/https://xenserver.org/blog/entry/set-windows-guest-vm-static-ip-address-in-xenserver.html.
      * On platforms without official support for network
        configuration inside a guest OS, network parameters are
        written to xenstore `vm-data/networks/<vif_device>' key.
        Parameters can be inspected by using `xenstore ls' and
        `xenstore read' tools on \*nix guests or through WMI
        interface on Windows guests. They can also be found in
        VM facts `instance.xenstore_data' key as returned by the
        module. It is up to the user to implement a boot time
        scripts or custom agent that reads the parameters from
        xenstore and configure network with given parameters.
        Take note that for xenstore data to become available
        inside a guest, a VM restart is needed hence module
        requires VM restart if any parameter is changed. This is
        a limitation of XenAPI and xenstore. Considering these
        limitations, network configuration through xenstore is
        most useful for bootstrapping newly deployed VMs, much
        less for reconfiguring existing ones. More info here:
        https://support.citrix.com/article/CTX226713.

[1mREQUIREMENTS:[0m  XenAPI


[1mAUTHOR[0m: Bojan Vitnik (@bvitnik) <bvitnik@mainstream.rs>

[1mEXAMPLES:[0m
- name: Create a VM from a template
  community.general.xenserver_guest:
    hostname: "{{ xenserver_hostname }}"
    username: "{{ xenserver_username }}"
    password: "{{ xenserver_password }}"
    folder: /testvms
    name: testvm_2
    state: poweredon
    template: CentOS 7
    disks:
      - size_gb: 10
        sr: my_sr
    hardware:
      num_cpus: 6
      num_cpu_cores_per_socket: 3
      memory_mb: 512
    cdrom:
      type: iso
      iso_name: guest-tools.iso
    networks:
      - name: VM Network
        mac: aa:bb:dd:aa:00:14
    wait_for_ip_address: true
  delegate_to: localhost
  register: deploy

- name: Create a VM template
  community.general.xenserver_guest:
    hostname: "{{ xenserver_hostname }}"
    username: "{{ xenserver_username }}"
    password: "{{ xenserver_password }}"
    folder: /testvms
    name: testvm_6
    is_template: true
    disk:
      - size_gb: 10
        sr: my_sr
    hardware:
      memory_mb: 512
      num_cpus: 1
  delegate_to: localhost
  register: deploy

- name: Rename a VM (requires the VM's UUID)
  community.general.xenserver_guest:
    hostname: "{{ xenserver_hostname }}"
    username: "{{ xenserver_username }}"
    password: "{{ xenserver_password }}"
    uuid: 421e4592-c069-924d-ce20-7e7533fab926
    name: new_name
    state: present
  delegate_to: localhost

- name: Remove a VM by UUID
  community.general.xenserver_guest:
    hostname: "{{ xenserver_hostname }}"
    username: "{{ xenserver_username }}"
    password: "{{ xenserver_password }}"
    uuid: 421e4592-c069-924d-ce20-7e7533fab926
    state: absent
  delegate_to: localhost

- name: Modify custom params (boot order)
  community.general.xenserver_guest:
    hostname: "{{ xenserver_hostname }}"
    username: "{{ xenserver_username }}"
    password: "{{ xenserver_password }}"
    name: testvm_8
    state: present
    custom_params:
      - key: HVM_boot_params
        value: {"order": "ndc"}
  delegate_to: localhost

- name: Customize network parameters
  community.general.xenserver_guest:
    hostname: "{{ xenserver_hostname }}"
    username: "{{ xenserver_username }}"
    password: "{{ xenserver_password }}"
    name: testvm_10
    networks:
      - name: VM Network
        ip: 192.168.1.100/24
        gateway: 192.168.1.1
      - type: dhcp
  delegate_to: localhost

[1mRETURN VALUES:[0m

   changes  Detected or made changes to VM.
        returned: always
        sample: [{hardware: [num_cpus]}, {disks_changed: [[], [size]]}, {disks_new: [{name: new-disk,
                name_desc: '', position: 2, size_gb: '4', vbd_userdevice: '2'}]}, {cdrom: [
              type, iso_name]}, {networks_changed: [[mac]]}, {networks_new: [{name: Pool-wide
                  network associated with eth2, position: 1, vif_device: '1'}]}, need_poweredoff]
        type: list

   instance  Metadata about the VM.
        returned: always
        sample:
          cdrom:
            type: none
          customization_agent: native
          disks:
          - name: testvm_11-0
            name_desc: ''
            os_device: xvda
            size: 42949672960
            sr: Local storage
            sr_uuid: 0af1245e-bdb0-ba33-1446-57a962ec4075
            vbd_userdevice: '0'
          - name: testvm_11-1
            name_desc: ''
            os_device: xvdb
            size: 42949672960
            sr: Local storage
            sr_uuid: 0af1245e-bdb0-ba33-1446-57a962ec4075
            vbd_userdevice: '1'
          domid: '56'
          folder: ''
          hardware:
            memory_mb: 8192
            num_cpu_cores_per_socket: 2
            num_cpus: 4
          home_server: ''
          is_template: false
          name: testvm_11
          name_desc: ''
          networks:
          - gateway: 192.168.0.254
            gatewayfffe
            ip: 192.168.0.200
            ip6:
            - fe80:0000:0000:0000:e9cb:625a:32c5:c291
            - fc00:0000:0000:0000:0000:0000:0000:0001
            mac: ba:91:3a:48:20:76
            mtu: '1500'
            name: Pool-wide network associated with eth1
            netmask: 255.255.255.128
            prefix: '25'
            prefix6: '64'
            vif_device: '0'
          other_config:
            base_template_name: Windows Server 2016 (64-bit)
            import_task: OpaqueRef:e43eb71c-45d6-5351-09ff-96e4fb7d0fa5
            install-methods: cdrom
            instant: 'true'
            mac_seed: f83e8d8a-cfdc-b105-b054-ef5cb416b77e
          platform:
            acpi: '1'
            apic: 'true'
            cores-per-socket: '2'
            device_id: '0002'
            hpet: 'true'
            nx: 'true'
            pae: 'true'
            timeoffset: '-25200'
            vga: std
            videoram: '8'
            viridian: 'true'
            viridian_reference_tsc: 'true'
            viridian_time_ref_count: 'true'
          state: poweredon
          uuid: e3c0b2d5-5f05-424e-479c-d3df8b3e7cda
          xenstore_data:
            vm-data: ''
        type: dict

