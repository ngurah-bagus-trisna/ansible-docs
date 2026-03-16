> MODULE [1mcommunity.general.profitbricks[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/profitbricks.py)

  Create, destroy, update, start, stop, and reboot a ProfitBricks
  virtual machine. When the virtual machine is created it can
  optionally wait for it to be 'running' before returning. This module
  has a dependency on profitbricks >= 1.0.0.
[1mDEPRECATED: [0m
	Reason: Module relies on library unsupported since 2021.
	Will be removed in: community.general 11.0.0
	Alternatives: Profitbricks has rebranded as Ionos Cloud and they provide a collection named ionoscloudsdk.ionoscloud. Whilst it is likely it will provide the features of this module, that has not been verified. Please refer to that collection's documentation for more details.


[1mOPTIONS[0m (red indicates it is required):

   assign_public_ip  This will assign the machine to the public LAN.
                     If no LAN exists with public Internet access it
                     is created.
        default: false
        type: bool

   auto_increment  Whether or not to increment a single number in the
                   name for created virtual machines.
        default: true
        type: bool

   bus     The bus type for the volume.
        choices: [IDE, VIRTIO]
        default: VIRTIO
        type: str

   cores   The number of CPU cores to allocate to the virtual machine.
        default: 2
        type: int

   count   The number of virtual machines to create.
        default: 1
        type: int

   cpu_family  The CPU family type to allocate to the virtual machine.
        choices: [AMD_OPTERON, INTEL_XEON]
        default: AMD_OPTERON
        type: str

   datacenter  The datacenter to provision this virtual machine.
        default: null
        type: str

   disk_type  The type of disk to be allocated.
        choices: [SSD, HDD]
        default: HDD
        type: str

   image   The system image ID for creating the virtual machine, for
           example `a3eae284-a2fe-11e4-b187-5f1f641608c8'.
        default: null
        type: str

   image_password  Password set for the administrative user.
        default: null
        type: str

   instance_ids  List of instance IDs, currently only used when
                 state='absent' to remove instances.
        default: []
        elements: str
        type: list

   lan     The ID of the LAN you wish to add the servers to.
        default: 1
        type: int

   location  The datacenter location. Use only if you want to create
             the Datacenter or else this value is ignored.
        choices: [us/las, de/fra, de/fkb]
        default: us/las
        type: str

   name    The name of the virtual machine.
        default: null
        type: str

   ram     The amount of memory to allocate to the virtual machine.
        default: 2048
        type: int

   remove_boot_volume  Remove the bootVolume of the virtual machine
                       you are destroying.
        default: true
        type: bool

   ssh_keys  Public SSH keys allowing access to the virtual machine.
        default: []
        elements: str
        type: list

   state   Create or terminate instances.
           The choices available are: `running', `stopped', `absent',
           `present'.
        default: present
        type: str

   subscription_password  THe ProfitBricks password. Overrides the
                          `PB_PASSWORD' environment variable.
        default: null
        type: str

   subscription_user  The ProfitBricks username. Overrides the
                      `PB_SUBSCRIPTION_ID' environment variable.
        default: null
        type: str

   volume_size  The size in GB of the boot volume.
        default: 10
        type: int

   wait    Wait for the instance to be in state 'running' before
           returning.
        default: true
        type: bool

   wait_timeout  How long before wait gives up, in seconds.
        default: 600
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  profitbricks


[1mAUTHOR[0m: Matt Baldwin (@baldwinSPC) <baldwin@stackpointcloud.com>

[1mEXAMPLES:[0m
# Note: These examples do not set authentication details, see the AWS Guide for details.

# Provisioning example
- name: Create three servers and enumerate their names
  community.general.profitbricks:
    datacenter: Tardis One
    name: web%02d.stackpointcloud.com
    cores: 4
    ram: 2048
    volume_size: 50
    cpu_family: INTEL_XEON
    image: a3eae284-a2fe-11e4-b187-5f1f641608c8
    location: us/las
    count: 3
    assign_public_ip: true

- name: Remove virtual machines
  community.general.profitbricks:
    datacenter: Tardis One
    instance_ids:
      - 'web001.stackpointcloud.com'
      - 'web002.stackpointcloud.com'
      - 'web003.stackpointcloud.com'
    wait_timeout: 500
    state: absent

- name: Start virtual machines
  community.general.profitbricks:
    datacenter: Tardis One
    instance_ids:
      - 'web001.stackpointcloud.com'
      - 'web002.stackpointcloud.com'
      - 'web003.stackpointcloud.com'
    wait_timeout: 500
    state: running

- name: Stop virtual machines
  community.general.profitbricks:
    datacenter: Tardis One
    instance_ids:
      - 'web001.stackpointcloud.com'
      - 'web002.stackpointcloud.com'
      - 'web003.stackpointcloud.com'
    wait_timeout: 500
    state: stopped

