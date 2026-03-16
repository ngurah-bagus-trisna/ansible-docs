> MODULE [1mcommunity.general.proxmox_backup_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_backup_info.py)

  Retrieve information such as backup times, VM name, VM ID, mode,
  backup type, and backup schedule using the Proxmox Server API.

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

   backup_jobs  If `true', the module will return all backup jobs
                information.
                If `false', the module will parse all backup jobs
                based on VM IDs and return a list of VMs' backup
                information.
                Mutually exclusive with `vm_id' and `vm_name'.
        default: false
        type: bool

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vm_id   The ID of the Proxmox VM.
           If defined, the returned list will contain backup jobs that
           have been parsed and filtered based on `vm_id' value.
           Mutually exclusive with `vm_name' and `backup_jobs'.
        default: null
        type: str

   vm_name  The name of the Proxmox VM.
            If defined, the returned list will contain backup jobs
            that have been parsed and filtered based on `vm_name'
            value.
            Mutually exclusive with `vm_id' and `backup_jobs'.
        default: null
        type: str

[1mATTRIBUTES:[0m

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

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Marzieh Raoufnezhad (@raoufnezhad) <raoufnezhad@gmail.com>, Maryam Mayabi (@mmayabi) <mayabi.ahm@gmail.com>

[1mEXAMPLES:[0m
- name: Print all backup information by VM ID and VM name
  community.general.proxmox_backup_info:
    api_user: 'myUser@pam'
    api_password: '*******'
    api_host: '192.168.20.20'

- name: Print Proxmox backup information for a specific VM based on its name
  community.general.proxmox_backup_info:
    api_user: 'myUser@pam'
    api_password: '*******'
    api_host: '192.168.20.20'
    vm_name: 'mailsrv'

- name: Print Proxmox backup information for a specific VM based on its VM ID
  community.general.proxmox_backup_info:
    api_user: 'myUser@pam'
    api_password: '*******'
    api_host: '192.168.20.20'
    vm_id: '150'

- name: Print Proxmox all backup job information
  community.general.proxmox_backup_info:
    api_user: 'myUser@pam'
    api_password: '*******'
    api_host: '192.168.20.20'
    backup_jobs: true

[1mRETURN VALUES:[0m

   backup_info  The return value provides backup job information based
                on VM ID or VM name, or total backup job information.
        elements: dict
        returned: on success, but can be empty
        type: list
        contains:

           bktype  The type of the backup.
          returned: on success
          sample: vzdump
          type: str

           enabled  `1' if backup is enabled else `0'.
          returned: on success
          sample: 1
          type: int

           id  The backup job ID.
          returned: on success
          sample: backup-83831498-c631
          type: str

           mode  The backup job mode such as snapshot.
          returned: on success
          sample: snapshot
          type: str

           next-run  The next backup time.
          returned: on success
          sample: '2024-12-28 11:30:00'
          type: str

           schedule  The backup job schedule.
          returned: on success
          sample: sat 15:00
          type: str

           storage  The backup storage location.
          returned: on success
          sample: local
          type: str

           vm_name  The VM name.
          returned: on success
          sample: test01
          type: str

           vmid  The VM ID.
          returned: on success
          sample: '100'
          type: str

