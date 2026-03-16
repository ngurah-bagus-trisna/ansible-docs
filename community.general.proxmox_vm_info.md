> MODULE [1mcommunity.general.proxmox_vm_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_vm_info.py)

  Retrieve information about one or more Proxmox VE virtual machines.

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

   config  Whether to retrieve the VM configuration along with VM
           status.
           If set to `none' (default), no configuration will be
           returned.
           If set to `current', the current running configuration will
           be returned.
           If set to `pending', the configuration with pending changes
           applied will be returned.
        choices: [none, current, pending]
        default: none
        type: str

   name    Restrict results to a specific virtual machine(s) by using
           their name.
           If VM(s) with the specified name do not exist in a cluster
           then the resulting list will be empty.
        default: null
        type: str

   network  Whether to retrieve the current network status.
            Requires enabled/running qemu-guest-agent on qemu VMs.
        default: false
        type: bool

   node    Restrict results to a specific Proxmox VE node.
        default: null
        type: str

   type    Restrict results to a specific virtual machine(s) type.
        choices: [all, qemu, lxc]
        default: all
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vmid    Restrict results to a specific virtual machine by using its
           ID.
           If VM with the specified vmid does not exist in a cluster
           then resulting list will be empty.
        default: null
        type: int

[1mATTRIBUTES:[0m

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full
        version_added: 9.0.0
        version_added_collection: community.general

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

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Sergei Antipov (@UnderGreen) <greendayonfire at gmail dot com>

[1mEXAMPLES:[0m
- name: List all existing virtual machines on node
  community.general.proxmox_vm_info:
    api_host: proxmoxhost
    api_user: root@pam
    api_token_id: '{{ token_id | default(omit) }}'
    api_token_secret: '{{ token_secret | default(omit) }}'
    node: node01

- name: List all QEMU virtual machines on node
  community.general.proxmox_vm_info:
    api_host: proxmoxhost
    api_user: root@pam
    api_password: '{{ password | default(omit) }}'
    node: node01
    type: qemu

- name: Retrieve information about specific VM by ID
  community.general.proxmox_vm_info:
    api_host: proxmoxhost
    api_user: root@pam
    api_password: '{{ password | default(omit) }}'
    node: node01
    type: qemu
    vmid: 101

- name: Retrieve information about specific VM by name and get current configuration
  community.general.proxmox_vm_info:
    api_host: proxmoxhost
    api_user: root@pam
    api_password: '{{ password | default(omit) }}'
    node: node01
    type: lxc
    name: lxc05.home.arpa
    config: current

[1mRETURN VALUES:[0m

   proxmox_vms  List of virtual machines.
        elements: dict
        returned: on success
        sample: [{cpu: 0.258944410905281, cpus: 1, disk: 0, diskread: 0, diskwrite: 0, id: qemu/100,
            maxcpu: 1, maxdisk: 34359738368, maxmem: 4294967296, mem: 35158379, name: pxe.home.arpa,
            netin: 99715803, netout: 14237835, node: pve, pid: 1947197, status: running, template: false,
            type: qemu, uptime: 135530, vmid: 100}, {cpu: 0, cpus: 1, disk: 0, diskread: 0,
            diskwrite: 0, id: qemu/101, maxcpu: 1, maxdisk: 0, maxmem: 536870912, mem: 0,
            name: test1, netin: 0, netout: 0, node: pve, status: stopped, template: false,
            type: qemu, uptime: 0, vmid: 101}]
        type: list

