> MODULE [1mcommunity.general.proxmox_backup[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_backup.py)

  Allows you to create backups of KVM and LXC guests in Proxmox VE
  cluster.
  Offers the GUI functionality of creating a single backup as well as
  using the run-now functionality from the cluster backup schedule.
  The mininum required privileges to use this module are `VM.Backup'
  and `Datastore.AllocateSpace' for the respective VMs and storage.
  Most options are optional and if unspecified will be chosen by the
  Cluster and its default values.
  Note that this module [1mis not idempotent[0m. It always starts a
  new backup (when not in check mode).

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

   backup_mode  The mode how Proxmox performs backups. The default is,
                to create a runtime snapshot including memory.
                Check
                https://pve.proxmox.com/pve-docs/chapter-vzdump.html#_backup_modes
                for an explanation of the differences.
        choices: [snapshot, suspend, stop]
        default: snapshot
        type: str

   bandwidth  Limit the I/O bandwidth (in KiB/s) to write backup. `0'
              is unlimited.
        default: null
        type: int

   change_detection_mode  Set the change detection mode (available
                          from Proxmox VE 8.3).
                          It is only used when backing up containers,
                          Proxmox silently ignores this option when
                          applied to kvm guests.
        choices: [legacy, data, metadata]
        default: null
        type: str

   compress  Enable additional compression of the backup archive.
             `0' will use the Proxmox recommended value, depending on
             your storage target.
        choices: ['0', '1', gzip, lzo, zstd]
        default: null
        type: str

   compression_threads  The number of threads zstd will use to
                        compress the backup.
                        `0' uses 50% of the available cores, anything
                        larger than `0' will use exactly as many
                        threads.
                        Is ignored if you specify `compress=gzip' or
                        `compress=lzo'.
        default: null
        type: int

   description  Specify the description of the backup.
                Needs to be a single line, newline and backslash need
                to be escaped as `\n' and `\\' respectively.
                If you need variable interpolation, you can set the
                content as usual through ansible jinja templating
                and/or let Proxmox substitute templates.
                Proxmox currently supports `{{cluster}}',
                `{{guestname}}', `{{node}}', and `{{vmid}}' as
                templating variables. Since this is also a jinja
                delimiter, you need to set these values as raw jinja.
        default: '{{guestname}}'
        type: str

   fleecing  Enable backup fleecing. Works only for virtual machines
             and their disks.
             Must be entered as a string, containing key-value pairs
             in a list.
        default: null
        type: str

   [1mmode[0m    Specifices the mode to select backup targets.
        choices: [include, all, pool]
        type: str

   node    Only execute the backup job for the given node.
           This option is usually used if `mode=all'.
           If you specify a node ID and your vmids or pool do not
           reside there, they will not be backed up!
        default: null
        type: str

   notification_mode  Determine which notification system to use.
        choices: [auto, legacy-sendmail, notification-system]
        default: auto
        type: str

   performance_tweaks  Enable other performance-related settings.
                       Must be entered as a string, containing comma
                       separated key-value pairs.
                       For example: `max-workers=2,pbs-entries-max=2'.
        default: null
        type: str

   pool    Specify a pool name to limit backups to guests to the given
           pool.
           Required, when `mode=pool'.
           Also required, when your user only has VM.Backup permission
           for this single pool.
        default: null
        type: str

   protected  Marks backups as protected.
              "Might fail, when the PBS backend has verify enabled due
              to this bug:
              https://bugzilla.proxmox.com/show_bug.cgi?id=4289".
        default: null
        type: bool

   retention  Use custom retention options instead of those from the
              default cluster configuration (which is usually
              `"keep-all=1"').
              Always requires Datastore.Allocate permission at the
              storage endpoint.
              Specifying a retention time other than `keep-all=1'
              might trigger pruning on the datastore, if an existing
              backup should be deleted due to your specified
              timeframe.
              Deleting requires `Datastore.Modify' or
              `Datastore.Prune' permissions on the backup storage.
        default: null
        type: str

   [1mstorage[0m  Store the backup archive on this storage.
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vmids   The instance IDs to be backed up.
           Only valid, if `mode=include'.
        default: null
        elements: int
        type: list

   wait    Wait for the backup to be finished.
           Fails, if job does not succeed successfully within the
           given timeout.
        default: false
        type: bool

   wait_timeout  Seconds to wait for the backup to be finished.
                 Will only be evaluated, if `wait=true'.
        default: 10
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

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Raphael Grieger (@IamLunchbox) <r.grieger@hotmail.com>

[1mEXAMPLES:[0m
- name: Backup all vms in the Proxmox cluster to storage mypbs
  community.general.proxmox_backup:
    api_user: root@pam
    api_password: secret
    api_host: node1
    storage: mypbs
    mode: all

- name: Backup VMID 100 by stopping it and set an individual retention
  community.general.proxmox_backup:
    api_user: root@pam
    api_password: secret
    api_host: node1
    backup-mode: stop
    mode: include
    retention: keep-daily=5, keep-last=14, keep-monthly=4, keep-weekly=4, keep-yearly=0
    storage: mypbs
    vmid: [100]

- name: Backup all vms on node node2 to storage mypbs and wait for the task to finish
  community.general.proxmox_backup:
    api_user: test@pve
    api_password: 1q2w3e
    api_host: node2
    storage: mypbs
    mode: all
    node: node2
    wait: true
    wait_timeout: 30

- name: Use all the options
  community.general.proxmox_backup:
    api_user: root@pam
    api_password: secret
    api_host: node1
    bandwidth: 1000
    backup_mode: suspend
    compress: zstd
    compression_threads: 0
    description: A single backup for {% raw %}{{ guestname }}{% endraw %}
    mode: include
    notification_mode: notification-system
    protected: true
    retention: keep-monthly=1, keep-weekly=1
    storage: mypbs
    vmids:
      - 100
      - 101

[1mRETURN VALUES:[0m

   backups  List of nodes and their task IDs.
        elements: dict
        returned: on success
        type: list
        contains:

           node  Node ID.
          returned: on success
          type: str

           status  Last known task status. Will be unknown, if
                   `wait=false'.
          choices: [unknown, success, failed]
          returned: on success
          type: str

           upid  Proxmox cluster UPID, which is needed to lookup task
                 info. Returns OK, when a cluster node did not create
                 a task after being called, for example due to no
                 matching targets.
          returned: on success
          type: str

