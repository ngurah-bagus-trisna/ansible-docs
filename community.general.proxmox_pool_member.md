> MODULE [1mcommunity.general.proxmox_pool_member[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_pool_member.py)

  Create or delete a pool member in Proxmox VE clusters.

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

   [1mmember[0m  Specify the member name.
           For `type=storage' it is a storage name.
           For `type=vm' either vmid or vm name could be used.
        type: str

   [1mpoolid[0m  The pool ID.
        aliases: [name]
        type: str

   state   Indicate desired state of the pool member.
        choices: [present, absent]
        default: present
        type: str

   type    Member type to add/remove from the pool.
        choices: [vm, storage]
        default: vm
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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
        support: full

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full
        version_added: 9.0.0
        version_added_collection: community.general

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Sergei Antipov (@UnderGreen) <greendayonfire@gmail.com>

[1mEXAMPLES:[0m
- name: Add new VM to Proxmox VE pool
  community.general.proxmox_pool_member:
    api_host: node1
    api_user: root@pam
    api_password: password
    poolid: test
    member: 101

- name: Add new storage to Proxmox VE pool
  community.general.proxmox_pool_member:
    api_host: node1
    api_user: root@pam
    api_password: password
    poolid: test
    member: zfs-data
    type: storage

- name: Remove VM from the Proxmox VE pool using VM name
  community.general.proxmox_pool_member:
    api_host: node1
    api_user: root@pam
    api_password: password
    poolid: test
    member: pxe.home.arpa
    state: absent

- name: Remove storage from the Proxmox VE pool
  community.general.proxmox_pool_member:
    api_host: node1
    api_user: root@pam
    api_password: password
    poolid: test
    member: zfs-storage
    type: storage
    state: absent

[1mRETURN VALUES:[0m

   member  Member name.
        returned: success
        sample: 101
        type: str

   msg     A short message on what the module did.
        returned: always
        sample: Member 101 deleted from the pool test
        type: str

   poolid  The pool ID.
        returned: success
        sample: test
        type: str

