> MODULE [1mcommunity.general.proxmox_node_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_node_info.py)

  Retrieve information about one or more Proxmox VE nodes.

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

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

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


[1mAUTHOR[0m: John Berninger (@jwbernin)

[1mEXAMPLES:[0m
- name: List existing nodes
  community.general.proxmox_node_info:
    api_host: proxmox1
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
  register: proxmox_nodes

[1mRETURN VALUES:[0m

   proxmox_nodes  List of Proxmox VE nodes.
        elements: dict
        returned: always, but can be empty
        type: list
        contains:

           cpu  Current CPU usage in fractional shares of this host's
                total available CPU.
          returned: on success
          type: float

           disk  Current local disk usage of this host.
          returned: on success
          type: int

           id  Identity of the node.
          returned: on success
          type: str

           level  Support level. Can be blank if not under a paid
                  support contract.
          returned: on success
          type: str

           maxcpu  Total number of available CPUs on this host.
          returned: on success
          type: int

           maxdisk  Size of local disk in bytes.
          returned: on success
          type: int

           maxmem  Memory size in bytes.
          returned: on success
          type: int

           mem  Used memory in bytes.
          returned: on success
          type: int

           node  Short hostname of this node.
          returned: on success
          type: str

           ssl_fingerprint  SSL fingerprint of the node certificate.
          returned: on success
          type: str

           status  Node status.
          returned: on success
          type: str

           type  Object type being returned.
          returned: on success
          type: str

           uptime  Node uptime in seconds.
          returned: on success
          type: int

