> MODULE [1mcommunity.general.proxmox_nic[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_nic.py)

  Allows you to create/update/delete a NIC on Qemu(KVM) Virtual
  Machines in a Proxmox VE cluster.

[1mOPTIONS[0m (red indicates it is required):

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

   bridge  Add this interface to the specified bridge device. The
           Proxmox VE default bridge is called `vmbr0'.
        default: null
        type: str

   firewall  Whether this interface should be protected by the
             firewall.
        default: false
        type: bool

   [1minterface[0m  Name of the interface, should be `net[n]' where `1 ≤ n ≤
              31'.
        type: str

   link_down  Whether this interface should be disconnected (like
              pulling the plug).
        default: false
        type: bool

   mac     `XX:XX:XX:XX:XX:XX' should be a unique MAC address. This is
           automatically generated if not specified.
           When not specified this module will keep the MAC address
           the same when changing an existing interface.
        default: null
        type: str

   model   The NIC emulator model.
        choices: [e1000, e1000-82540em, e1000-82544gc, e1000-82545em, i82551, i82557b, i82559er, ne2k_isa,
          ne2k_pci, pcnet, rtl8139, virtio, vmxnet3]
        default: virtio
        type: str

   mtu     Force MTU, for `virtio' model only, setting will be ignored
           otherwise.
           Set to `1' to use the bridge MTU.
           Value should be `1 ≤ n ≤ 65520'.
        default: null
        type: int

   name    Specifies the VM name. Only used on the configuration web
           interface.
           Required only for `state=present'.
        default: null
        type: str

   queues  Number of packet queues to be used on the device.
           Value should be `0 ≤ n ≤ 16'.
        default: null
        type: int

   rate    Rate limit in MBps (MegaBytes per second) as floating point
           number.
        default: null
        type: float

   state   Indicates desired state of the NIC.
        choices: [present, absent]
        default: present
        type: str

   tag     VLAN tag to apply to packets on this interface.
           Value should be `1 ≤ n ≤ 4094'.
        default: null
        type: int

   trunks  List of VLAN trunks to pass through this interface.
        default: null
        elements: int
        type: list

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vmid    Specifies the instance ID.
        default: null
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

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


[1mAUTHOR[0m: Lammert Hellinga (@Kogelvis) <lammert@hellinga.it>

[1mEXAMPLES:[0m
- name: Create NIC net0 targeting the vm by name
  community.general.proxmox_nic:
    api_user: root@pam
    api_password: secret
    api_host: proxmoxhost
    name: my_vm
    interface: net0
    bridge: vmbr0
    tag: 3

- name: Create NIC net0 targeting the vm by id
  community.general.proxmox_nic:
    api_user: root@pam
    api_password: secret
    api_host: proxmoxhost
    vmid: 103
    interface: net0
    bridge: vmbr0
    mac: "12:34:56:C0:FF:EE"
    firewall: true

- name: Delete NIC net0 targeting the vm by name
  community.general.proxmox_nic:
    api_user: root@pam
    api_password: secret
    api_host: proxmoxhost
    name: my_vm
    interface: net0
    state: absent

[1mRETURN VALUES:[0m

   msg     A short message.
        returned: always
        sample: Nic net0 unchanged on VM with vmid 103
        type: str

   vmid    The VM vmid.
        returned: success
        sample: 115
        type: int

