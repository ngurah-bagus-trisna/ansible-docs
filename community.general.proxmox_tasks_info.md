> MODULE [1mcommunity.general.proxmox_tasks_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_tasks_info.py)

  Retrieve information about one or more Proxmox VE tasks.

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

   [1mnode[0m    Node where to get tasks.
        type: str

   task    Return specific task.
        aliases: [upid, name]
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

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Andreas Botzner (@paginabianca) <andreas at botzner dot com>

[1mEXAMPLES:[0m
- name: List tasks on node01
  community.general.proxmox_tasks_info:
    api_host: proxmoxhost
    api_user: root@pam
    api_password: '{{ password | default(omit) }}'
    api_token_id: '{{ token_id | default(omit) }}'
    api_token_secret: '{{ token_secret | default(omit) }}'
    node: node01
  register: result

- name: Retrieve information about specific tasks on node01
  community.general.proxmox_tasks_info:
    api_host: proxmoxhost
    api_user: root@pam
    api_password: '{{ password | default(omit) }}'
    api_token_id: '{{ token_id | default(omit) }}'
    api_token_secret: '{{ token_secret | default(omit) }}'
    task: 'UPID:node01:00003263:16167ACE:621EE230:srvreload:networking:root@pam:'
    node: node01
  register: proxmox_tasks

[1mRETURN VALUES:[0m

   msg     Short message.
        returned: on failure
        sample: 'Task: UPID:xyz:xyz does not exist on node: proxmoxnode'
        type: str

   proxmox_tasks  List of tasks.
        elements: dict
        returned: on success
        type: list
        contains:

           endtime  Endtime of the task.
          returned: on success, can be absent
          type: int

           failed  If the task failed.
          returned: when status is defined
          type: bool

           id  ID of the task.
          returned: on success
          type: str

           node  Node name.
          returned: on success
          type: str

           pid  PID of the task.
          returned: on success
          type: int

           pstart  Pastart of the task.
          returned: on success
          type: int

           starttime  Starting time of the task.
          returned: on success
          type: int

           status  Status of the task.
          returned: on success, can be absent
          type: str

           type  Type of the task.
          returned: on success
          type: str

           upid  UPID of the task.
          returned: on success
          type: str

           user  User that owns the task.
          returned: on success
          type: str

