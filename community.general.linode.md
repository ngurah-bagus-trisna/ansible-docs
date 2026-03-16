> MODULE [1mcommunity.general.linode[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/linode.py)

  Manage Linode Public Cloud instances and optionally wait for it to
  be 'running'.

[1mOPTIONS[0m (red indicates it is required):

   additional_disks  List of dictionaries for creating additional
                     disks that are added to the Linode configuration
                     settings.
                     Dictionary takes Size, Label, Type. Size is in
                     MB.
        default: null
        elements: dict
        type: list

   alert_bwin_enabled  Set status of bandwidth in alerts.
        default: null
        type: bool

   alert_bwin_threshold  Set threshold in MB of bandwidth in alerts.
        default: null
        type: int

   alert_bwout_enabled  Set status of bandwidth out alerts.
        default: null
        type: bool

   alert_bwout_threshold  Set threshold in MB of bandwidth out alerts.
        default: null
        type: int

   alert_bwquota_enabled  Set status of bandwidth quota alerts as
                          percentage of network transfer quota.
        default: null
        type: bool

   alert_bwquota_threshold  Set threshold in MB of bandwidth quota
                            alerts.
        default: null
        type: int

   alert_cpu_enabled  Set status of receiving CPU usage alerts.
        default: null
        type: bool

   alert_cpu_threshold  Set percentage threshold for receiving CPU
                        usage alerts. Each CPU core adds 100% to
                        total.
        default: null
        type: int

   alert_diskio_enabled  Set status of receiving disk IO alerts.
        default: null
        type: bool

   alert_diskio_threshold  Set threshold for average IO ops/sec over 2
                           hour period.
        default: null
        type: int

   [1mapi_key[0m  Linode API key.
            `LINODE_API_KEY' environment variable can be used instead.
        type: str

   backupweeklyday  Day of the week to take backups.
        default: null
        type: int

   backupwindow  The time window in which backups will be taken.
        default: null
        type: int

   datacenter  Datacenter to create an instance in (Linode
               Datacenter).
        default: null
        type: int

   displaygroup  Add the instance to a Display Group in Linode
                 Manager.
        default: ''
        type: str

   distribution  Distribution to use for the instance (Linode
                 Distribution).
        default: null
        type: int

   kernel_id  Kernel to use for the instance (Linode Kernel).
        default: null
        type: int

   linode_id  Unique ID of a Linode server. This value is read-only in
              the sense that if you specify it on creation of a Linode
              it will not be used. The Linode API generates these IDs
              and we can those generated value here to reference a
              Linode more specifically. This is useful for
              idempotence.
        aliases: [lid]
        default: null
        type: int

   [1mname[0m    Name to give the instance (alphanumeric, dashes,
           underscore).
           To keep sanity on the Linode Web Console, name is prepended
           with `LinodeID-'.
        type: str

   password  Root password to apply to a new server (auto generated if
             missing).
        default: null
        type: str

   payment_term  Payment term to use for the instance (payment term in
                 months).
        choices: [1, 12, 24]
        default: 1
        type: int

   plan    Plan to use for the instance (Linode plan).
        default: null
        type: int

   private_ip  Add private IPv4 address when Linode is created.
               Default is `false'.
        default: null
        type: bool

   ssh_pub_key  SSH public key applied to root user.
        default: null
        type: str

   state   Indicate desired state of the resource.
        choices: [absent, active, deleted, present, restarted, started, stopped]
        default: present
        type: str

   swap    Swap size in MB.
        default: 512
        type: int

   wait    Wait for the instance to be in state `running' before
           returning.
        default: true
        type: bool

   wait_timeout  How long before wait gives up, in seconds.
        default: 300
        type: int

   watchdog  Set status of Lassie watchdog.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Please note, linode-python does not have python 3
        support.
      * This module uses the now deprecated v3 of the Linode
        API.
      * Please review https://www.linode.com/api/linode for
        determining the required parameters.

[1mREQUIREMENTS:[0m  linode-python


[1mAUTHOR[0m: Vincent Viallet (@zbal)

[1mEXAMPLES:[0m
- name: Create a new Linode
  community.general.linode:
    name: linode-test1
    plan: 1
    datacenter: 7
    distribution: 129
    state: present
  register: linode_creation

- name: Create a server with a private IP Address
  community.general.linode:
    module: linode
    api_key: 'longStringFromLinodeApi'
    name: linode-test1
    plan: 1
    datacenter: 2
    distribution: 99
    password: 'superSecureRootPassword'
    private_ip: true
    ssh_pub_key: 'ssh-rsa qwerty'
    swap: 768
    wait: true
    wait_timeout: 600
    state: present
  delegate_to: localhost
  register: linode_creation

- name: Fully configure new server
  community.general.linode:
    api_key: 'longStringFromLinodeApi'
    name: linode-test1
    plan: 4
    datacenter: 2
    distribution: 99
    kernel_id: 138
    password: 'superSecureRootPassword'
    private_ip: true
    ssh_pub_key: 'ssh-rsa qwerty'
    swap: 768
    wait: true
    wait_timeout: 600
    state: present
    alert_bwquota_enabled: true
    alert_bwquota_threshold: 80
    alert_bwin_enabled: true
    alert_bwin_threshold: 10
    alert_cpu_enabled: true
    alert_cpu_threshold: 210
    alert_bwout_enabled: true
    alert_bwout_threshold: 10
    alert_diskio_enabled: true
    alert_diskio_threshold: 10000
    backupweeklyday: 1
    backupwindow: 2
    displaygroup: 'test'
    additional_disks:
      - {Label: 'disk1', Size: 2500, Type: 'raw'}
      - {Label: 'newdisk', Size: 2000}
    watchdog: true
  delegate_to: localhost
  register: linode_creation

- name: Ensure a running server (create if missing)
  community.general.linode:
    api_key: 'longStringFromLinodeApi'
    name: linode-test1
    plan: 1
    datacenter: 2
    distribution: 99
    password: 'superSecureRootPassword'
    ssh_pub_key: 'ssh-rsa qwerty'
    swap: 768
    wait: true
    wait_timeout: 600
    state: present
  delegate_to: localhost
  register: linode_creation

- name: Delete a server
  community.general.linode:
    api_key: 'longStringFromLinodeApi'
    name: linode-test1
    linode_id: "{{ linode_creation.instance.id }}"
    state: absent
  delegate_to: localhost

- name: Stop a server
  community.general.linode:
    api_key: 'longStringFromLinodeApi'
    name: linode-test1
    linode_id: "{{ linode_creation.instance.id }}"
    state: stopped
  delegate_to: localhost

- name: Reboot a server
  community.general.linode:
    api_key: 'longStringFromLinodeApi'
    name: linode-test1
    linode_id: "{{ linode_creation.instance.id }}"
    state: restarted
  delegate_to: localhost

