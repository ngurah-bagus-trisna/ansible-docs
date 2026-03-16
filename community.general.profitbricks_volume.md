> MODULE [1mcommunity.general.profitbricks_volume[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/profitbricks_volume.py)

  Allows you to create or remove a volume from a ProfitBricks
  datacenter. This module has a dependency on profitbricks >= 1.0.0.
[1mDEPRECATED: [0m
	Reason: Module relies on library unsupported since 2021.
	Will be removed in: community.general 11.0.0
	Alternatives: Profitbricks has rebranded as Ionos Cloud and they provide a collection named ionoscloudsdk.ionoscloud. Whilst it is likely it will provide the features of this module, that has not been verified. Please refer to that collection's documentation for more details.


[1mOPTIONS[0m (red indicates it is required):

   auto_increment  Whether or not to increment a single number in the
                   name for created virtual machines.
        default: true
        type: bool

   bus     The bus type.
        choices: [IDE, VIRTIO]
        default: VIRTIO
        type: str

   count   The number of volumes you wish to create.
        default: 1
        type: int

   datacenter  The datacenter in which to create the volumes.
        default: null
        type: str

   disk_type  The disk type of the volume.
        choices: [HDD, SSD]
        default: HDD
        type: str

   image   The system image ID for the volume, for example
           `a3eae284-a2fe-11e4-b187-5f1f641608c8'. This can also be a
           snapshot image ID.
        default: null
        type: str

   image_password  Password set for the administrative user.
        default: null
        type: str

   instance_ids  List of instance IDs, currently only used when
                 `state=absent' to remove instances.
        default: []
        elements: str
        type: list

   licence_type  The licence type for the volume. This is used when
                 the image is non-standard.
                 The available choices are: `LINUX', `WINDOWS',
                 `UNKNOWN', `OTHER'.
        default: UNKNOWN
        type: str

   name    The name of the volumes. You can enumerate the names using
           auto_increment.
        default: null
        type: str

   server  Server name to attach the volume to.
        default: null
        type: str

   size    The size of the volume.
        default: 10
        type: int

   ssh_keys  Public SSH keys allowing access to the virtual machine.
        default: []
        elements: str
        type: list

   state   Create or terminate datacenters.
           The available choices are: `present', `absent'.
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

   wait    Wait for the datacenter to be created before returning.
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
- name: Create multiple volumes
  community.general.profitbricks_volume:
    datacenter: Tardis One
    name: vol%02d
    count: 5
    auto_increment: true
    wait_timeout: 500
    state: present

- name: Remove Volumes
  community.general.profitbricks_volume:
    datacenter: Tardis One
    instance_ids:
      - 'vol01'
      - 'vol02'
    wait_timeout: 500
    state: absent

