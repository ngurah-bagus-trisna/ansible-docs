> MODULE [1mcommunity.general.proxmox_storage_contents_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_storage_contents_info.py)

  Retrieves information about stored objects on a specific storage
  attached to a node.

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

   content  Filter on a specific content type.
        choices: [all, backup, rootdir, images, iso]
        default: all
        type: str

   [1mnode[0m    Proxmox node to which the storage is attached.
        type: str

   [1mstorage[0m  Only return content stored on that specific storage.
        aliases: [name]
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vmid    Filter on a specific VMID.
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


[1mAUTHOR[0m: Julian Vanden Broeck (@l00ptr)

[1mEXAMPLES:[0m
- name: List existing storages
  community.general.proxmox_storage_contents_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
    storage: lvm2
    content: backup
    vmid: 130

[1mRETURN VALUES:[0m

   proxmox_storage_content  Content of of storage attached to a node.
        elements: dict
        returned: success
        type: list
        contains:

           content  Proxmox content of listed objects on this storage.
          returned: success
          type: str

           ctime  Creation time of the listed objects.
          returned: success
          type: str

           format  Format of the listed objects (can be `raw',
                   `pbs-vm', `iso',...).
          returned: success
          type: str

           size  Size of the listed objects.
          returned: success
          type: int

           subtype  Subtype of the listed objects (can be `qemu' or
                    `lxc').
          returned: When storage is dedicated to backup, typically on PBS storage.
          type: str

           verification  Backup verification status of the listed
                         objects.
          returned: When storage is dedicated to backup, typically on PBS storage.
          sample:
            state: ok
            upid: 'UPID:backup-srv:00130F49:1A12D8375:00001CD7:657A2258:verificationjob:daily\x3av\x2dd0cc18c5\x2d8707:root@pam:'
          type: dict

           volid  Volume identifier of the listed objects.
          returned: success
          type: str

