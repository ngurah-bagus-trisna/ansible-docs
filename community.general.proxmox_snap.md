> MODULE [1mcommunity.general.proxmox_snap[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_snap.py)

  Allows you to create/delete/restore snapshots from instances in
  Proxmox VE cluster.
  Supports both KVM and LXC, OpenVZ has not been tested, as it is no
  longer supported on Proxmox VE.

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

   description  Specify the description for the snapshot. Only used on
                the configuration web interface.
                This is saved as a comment inside the configuration
                file.
        default: null
        type: str

   force   For removal from config file, even if removing disk
           snapshot fails.
        default: false
        type: bool

   hostname  The instance name.
        default: null
        type: str

   retention  Remove old snapshots if there are more than `retention'
              snapshots.
              If `retention' is set to `0', all snapshots will be
              kept.
              This is only used when `state=present' and when an
              actual snapshot is created. If no snapshot is created,
              all existing snapshots will be kept.
        default: 0
        type: int

   snapname  Name of the snapshot that has to be
             created/deleted/restored.
        default: ansible_snap
        type: str

   state   Indicate desired state of the instance snapshot.
           The `rollback' value was added in community.general 4.8.0.
        choices: [present, absent, rollback]
        default: present
        type: str

   timeout  Timeout for operations.
        default: 30
        type: int

   unbind  This option only applies to LXC containers.
           Allows to snapshot a container even if it has configured
           mountpoints.
           Temporarily disables all configured mountpoints, takes
           snapshot, and finally restores original configuration.
           If running, the container will be stopped and restarted to
           apply config changes.
           Due to restrictions in the Proxmox API this option can only
           be used authenticating as `root@pam' with `api_password',
           API tokens do not work either.
           See
           https://pve.proxmox.com/pve-docs/api-viewer/#/nodes/{node}/lxc/{vmid}/config
           (PUT tab) for more details.
        default: false
        type: bool

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vmid    The instance ID.
           If not set, will be fetched from PromoxAPI based on the
           hostname.
        default: null
        type: str

   vmstate  Snapshot includes RAM.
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
        support: none

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full
        version_added: 9.0.0
        version_added_collection: community.general

[1mNOTES:[0m
      * Requires proxmoxer and requests modules on host. These
        modules can be installed with pip.

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Jeffrey van Pelt (@Thulium-Drake)

[1mEXAMPLES:[0m
- name: Create new container snapshot
  community.general.proxmox_snap:
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    vmid: 100
    state: present
    snapname: pre-updates

- name: Create new container snapshot and keep only the 2 newest snapshots
  community.general.proxmox_snap:
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    vmid: 100
    state: present
    snapname: snapshot-42
    retention: 2

- name: Create new snapshot for a container with configured mountpoints
  community.general.proxmox_snap:
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    vmid: 100
    state: present
    unbind: true # requires root@pam+password auth, API tokens are not supported
    snapname: pre-updates

- name: Remove container snapshot
  community.general.proxmox_snap:
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    vmid: 100
    state: absent
    snapname: pre-updates

- name: Rollback container snapshot
  community.general.proxmox_snap:
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    vmid: 100
    state: rollback
    snapname: pre-updates

