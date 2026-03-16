> MODULE [1mcommunity.general.proxmox_storage_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_storage_info.py)

  Retrieve information about one or more Proxmox VE storages.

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

   storage  Only return information on a specific storage.
        aliases: [name]
        default: null
        type: str

   type    Filter on a specific storage type.
        default: null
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

[1mNOTES:[0m
      * Storage specific options can be returned by this module,
        please look at the documentation at
        https://pve.proxmox.com/wiki/Storage.

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Tristan Le Guern (@tleguern)

[1mEXAMPLES:[0m
- name: List existing storages
  community.general.proxmox_storage_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
  register: proxmox_storages

- name: List NFS storages only
  community.general.proxmox_storage_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
    type: nfs
  register: proxmox_storages_nfs

- name: Retrieve information about the lvm2 storage
  community.general.proxmox_storage_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
    storage: lvm2
  register: proxmox_storage_lvm

[1mRETURN VALUES:[0m

   proxmox_storages  List of storage pools.
        elements: dict
        returned: on success
        type: list
        contains:

           content  Proxmox content types available in this storage.
          elements: str
          returned: on success
          type: list

           digest  Storage's digest.
          returned: on success
          type: str

           nodes  List of nodes associated to this storage.
          elements: str
          returned: on success, if storage is not local
          type: list

           path  Physical path to this storage.
          returned: on success
          type: str

           prune-backups  Backup retention options.
          elements: dict
          returned: on success
          type: list

           shared  Is this storage shared.
          returned: on success
          type: bool

           storage  Storage name.
          returned: on success
          type: str

           type  Storage type.
          returned: on success
          type: str

