> MODULE [1mcommunity.general.proxmox[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox.py)

  Allows you to create/delete/stop instances in Proxmox VE cluster.
  The module automatically detects containerization type (lxc for PVE
  4, openvz for older).
  Since community.general 4.0.0 on, there are no more default values.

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

   clone   ID of the container to be cloned.
           `description', `hostname', and `pool' will be copied from
           the cloned container if not specified.
           The type of clone created is defined by the `clone_type'
           parameter.
           This operator is only supported for Proxmox clusters that
           use LXC containerization (PVE version >= 4).
        default: null
        type: int

   clone_type  Type of the clone created.
               `full' creates a full clone, and `storage' must be
               specified.
               `linked' creates a linked clone, and the cloned
               container must be a template container.
               `opportunistic' creates a linked clone if the cloned
               container is a template container, and a full clone if
               not. `storage' may be specified, if not it will fall
               back to the default.
        choices: [full, linked, opportunistic]
        default: opportunistic
        type: str

   cores   Specify number of cores per socket.
        default: null
        type: int

   cpus    Number of allocated cpus for instance.
        default: null
        type: int

   cpuunits  CPU weight for a VM.
        default: null
        type: int

   description  Specify the description for the container. Only used
                on the configuration web interface.
                This is saved as a comment inside the configuration
                file.
        default: null
        type: str

   disk    This option was previously described as "hard disk size in
           GB for instance" however several formats describing a lxc
           mount are permitted.
           Older versions of Proxmox will accept a numeric value for
           size using the `storage' parameter to automatically choose
           which storage to allocate from, however new versions
           enforce the `<STORAGE>:<SIZE>' syntax.
           Additional options are available by using some combination
           of the following key-value pairs as a comma-delimited list
           `[volume=]<volume> [,acl=<1|0>]
           [,mountoptions=<opt[;opt...] [,quota=<1|0>]
           [,replicate=<1|0>] [,ro=<1|0>] [,shared=<1|0>]
           [,size=<DiskSize>]'.
           See https://pve.proxmox.com/wiki/Linux_Container for a full
           description.
           This option is mutually exclusive with `disk_volume'.
        default: null
        type: str

   disk_volume  Specify a hash/dictionary of the `rootfs' disk.
                See
                https://pve.proxmox.com/wiki/Linux_Container#pct_mount_points
                for a full description.
                This option is mutually exclusive with `storage' and
                `disk'.
        default: null
        type: dict
        suboptions:

           host_path  `disk_volume.host_path' defines a bind or device
                      path on the PVE host to use for the `rootfs'.
                      Mutually exclusive with `disk_volume.storage',
                      `disk_volume.volume', and `disk_volume.size'.
          default: null
          type: path

           options  `disk_volume.options' is a dict of extra options.
                    The value of any given option must be a string,
                    for example `"1"'.
          default: null
          type: dict

           size  `disk_volume.size' is the size of the storage to use.
                 The size is given in GiB.
                 Required only if `disk_volume.storage' is defined,
                 and mutually exclusive with `disk_volume.host_path'.
          default: null
          type: int

           storage  `disk_volume.storage' is the storage identifier of
                    the storage to use for the `rootfs'.
                    Mutually exclusive with `disk_volume.host_path'.
          default: null
          type: str

           volume  `disk_volume.volume' is the name of an existing
                   volume.
                   If not defined, the module will check if one
                   exists. If not, a new volume will be created.
                   If defined, the volume must exist under that name.
                   Required only if `disk_volume.storage' is defined,
                   and mutually exclusive with
                   `disk_volume.host_path'.
          default: null
          type: str

   features  Specifies a list of features to be enabled. For valid
             options, see
             https://pve.proxmox.com/wiki/Linux_Container#pct_options.
             Some features require the use of a privileged container.
        default: null
        elements: str
        type: list

   force   Forcing operations.
           Can be used only with states `present', `stopped',
           `restarted'.
           With `state=present' force option allow to overwrite
           existing container.
           With states `stopped', `restarted' allow to force stop
           instance.
        default: false
        type: bool

   hookscript  Script that will be executed during various steps in
               the containers lifetime.
        default: null
        type: str

   hostname  The instance hostname.
             Required only for `state=present'.
             Must be unique if vmid is not passed.
        default: null
        type: str

   ip_address  Specifies the address the container will be assigned.
        default: null
        type: str

   memory  Memory size in MB for instance.
        default: null
        type: int

   mount_volumes  Specify additional mounts (separate disks) for the
                  container. As a hash/dictionary defining mount
                  points.
                  See
                  https://pve.proxmox.com/wiki/Linux_Container#pct_mount_points
                  for a full description.
                  This Option is mutually exclusive with `mounts'.
        default: null
        elements: dict
        type: list
        suboptions:

           host_path  `mount_volumes[].host_path' defines a bind or
                      device path on the PVE host to use for the
                      `rootfs'.
                      Mutually exclusive with
                      `mount_volumes[].storage',
                      `mount_volumes[].volume', and
                      `mount_volumes[].size'.
          default: null
          type: path

           [1mid[0m  `mount_volumes[].id' is the identifier of the mount
               point written as `mp[n]'.
          type: str

           [1mmountpoint[0m  `mount_volumes[].mountpoint' is the mount point
                       of the volume.
          type: path

           options  `mount_volumes[].options' is a dict of extra
                    options.
                    The value of any given option must be a string,
                    for example `"1"'.
          default: null
          type: dict

           size  `mount_volumes[].size' is the size of the storage to
                 use.
                 The size is given in GiB.
                 Required only if `mount_volumes[].storage' is defined
                 and mutually exclusive with
                 `mount_volumes[].host_path'.
          default: null
          type: int

           storage  `mount_volumes[].storage' is the storage
                    identifier of the storage to use.
                    Mutually exclusive with
                    `mount_volumes[].host_path'.
          default: null
          type: str

           volume  `mount_volumes[].volume' is the name of an existing
                   volume.
                   If not defined, the module will check if one
                   exists. If not, a new volume will be created.
                   If defined, the volume must exist under that name.
                   Required only if `mount_volumes[].storage' is
                   defined and mutually exclusive with
                   `mount_volumes[].host_path'.
          default: null
          type: str

   mounts  Specifies additional mounts (separate disks) for the
           container. As a hash/dictionary defining mount points as
           strings.
           This Option is mutually exclusive with `mount_volumes'.
        default: null
        type: dict

   nameserver  Sets DNS server IP address for a container.
        default: null
        type: str

   netif   Specifies network interfaces for the container. As a
           hash/dictionary defining interfaces.
        default: null
        type: dict

   node    Proxmox VE node on which to operate.
           Only required for `state=present'.
           For every other states it will be autodiscovered.
        default: null
        type: str

   onboot  Specifies whether a VM will be started during system
           bootup.
        default: null
        type: bool

   ostemplate  The template for VM creating.
               Required only for `state=present'.
        default: null
        type: str

   ostype  Specifies the `ostype' of the LXC container.
           If set to `auto', no `ostype' will be provided on instance
           creation.
        choices: [auto, debian, devuan, ubuntu, centos, fedora, opensuse, archlinux, alpine, gentoo,
          nixos, unmanaged]
        default: auto
        type: str

   password  The instance root password.
        default: null
        type: str

   pool    Add the new VM to the specified pool.
        default: null
        type: str

   pubkey  Public key to add to /root/.ssh/authorized_keys. This was
           added on Proxmox 4.2, it is ignored for earlier versions.
        default: null
        type: str

   purge   Remove container from all related configurations.
           For example backup jobs, replication jobs, or HA.
           Related ACLs and Firewall entries will always be removed.
           Used with `state=absent'.
        default: false
        type: bool

   searchdomain  Sets DNS search domain for a container.
        default: null
        type: str

   startup  Specifies the startup order of the container.
            Use `order=#' where `#' is a non-negative number to define
            the general startup order. Shutdown in done with reverse
            ordering.
            Use `up=#' where `#' is in seconds, to specify a delay to
            wait before the next VM is started.
            Use `down=#' where `#' is in seconds, to specify a delay
            to wait before the next VM is stopped.
        default: null
        elements: str
        type: list

   state   Indicate desired state of the instance.
           `template' was added in community.general 8.1.0.
        choices: [present, started, absent, stopped, restarted, template]
        default: present
        type: str

   storage  Target storage.
            This option is mutually exclusive with `disk_volume' and
            `mount_volumes'.
        default: local
        type: str

   swap    Swap memory size in MB for instance.
        default: null
        type: int

   tags    List of tags to apply to the container.
           Tags must start with `[a-z0-9_]' followed by zero or more
           of the following characters `[a-z0-9_-+.]'.
           Tags are only available in Proxmox 7+.
        default: null
        elements: str
        type: list

   timeout  Timeout for operations.
        default: 30
        type: int

   timezone  Timezone used by the container, accepts values like
             `Europe/Paris'.
             The special value `host' configures the same timezone
             used by Proxmox host.
        default: null
        type: str

   unprivileged  Indicate if the container should be unprivileged.
                 The default change to `true' in community.general
                 7.0.0. It used to be `false' before.
        default: true
        type: bool

   update  If `true', the container will be updated with new values.
           The current default value of `false' is deprecated and
           should will change to `true' in community.general 11.0.0.
           Please set `update' explicitly to `false' or `true' to
           avoid surprises and get rid of the deprecation warning.
        default: null
        type: bool

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

   vmid    Specifies the instance ID.
           If not set the next available ID will be fetched from
           ProxmoxAPI.
        default: null
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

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

[1mSEE ALSO:[0m
      * Module community.general.proxmox_vm_info

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Sergei Antipov (@UnderGreen)

[1mEXAMPLES:[0m
- name: Create new container with minimal options
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'

- name: Create new container with minimal options specifying disk storage location and size
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    disk: 'local-lvm:20'

- name: Create new container with minimal options specifying disk storage location and size via disk_volume
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    disk_volume:
      storage: local
      size: 20

- name: Create new container with hookscript and description
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    hookscript: 'local:snippets/vm_hook.sh'
    description: created with ansible

- name: Create new container automatically selecting the next available vmid.
  community.general.proxmox:
    node: 'uk-mc02'
    api_user: 'root@pam'
    api_password: '1q2w3e'
    api_host: 'node1'
    password: '123456'
    hostname: 'example.org'
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'

- name: Create new container with minimal options with force(it will rewrite existing container)
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    force: true

- name: Create new container with minimal options use environment PROXMOX_PASSWORD variable(you should export it before)
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'

- name: Create new container with minimal options defining network interface with dhcp
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    netif:
      net0: "name=eth0,ip=dhcp,ip6=dhcp,bridge=vmbr0"

- name: Create new container with minimal options defining network interface with static ip
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    netif:
      net0: "name=eth0,gw=192.168.0.1,ip=192.168.0.2/24,bridge=vmbr0"

- name: Create new container with more options defining network interface with static ip4 and ip6 with vlan-tag and mtu
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    netif:
      net0: "name=eth0,gw=192.168.0.1,ip=192.168.0.2/24,ip6=fe80::1227/64,gw6=fe80::1,bridge=vmbr0,firewall=1,tag=934,mtu=1500"

- name: Create new container with minimal options defining a mount with 8GB
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    mounts:
      mp0: "local:8,mp=/mnt/test/"

- name: Create new container with minimal options defining a mount with 8GB using mount_volumes
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    mount_volumes:
      - id: mp0
        storage: local
        size: 8
        mountpoint: /mnt/test

- name: Create new container with minimal options defining a cpu core limit
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    cores: 2

- name: Create new container with minimal options and same timezone as proxmox host
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    timezone: host

- name: Create a new container with nesting enabled and allows the use of CIFS/NFS inside the container.
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    password: 123456
    hostname: example.org
    ostemplate: 'local:vztmpl/ubuntu-14.04-x86_64.tar.gz'
    features:
      - nesting=1
      - mount=cifs,nfs

- name: >
    Create a linked clone of the template container with id 100. The newly created container with be a
    linked clone, because no storage parameter is defined
  community.general.proxmox:
    vmid: 201
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    clone: 100
    hostname: clone.example.org

- name: Create a full clone of the container with id 100
  community.general.proxmox:
    vmid: 201
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    clone: 100
    hostname: clone.example.org
    storage: local

- name: Update container configuration
  community.general.proxmox:
    vmid: 100
    node: uk-mc02
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    netif:
      net0: "name=eth0,gw=192.168.0.1,ip=192.168.0.3/24,bridge=vmbr0"
    update: true

- name: Start container
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    state: started

- name: >
    Start container with mount. You should enter a 90-second timeout because servers
    with additional disks take longer to boot
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    state: started
    timeout: 90

- name: Stop container
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    state: stopped

- name: Stop container with force
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    force: true
    state: stopped

- name: Restart container(stopped or mounted container you can't restart)
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    state: restarted

- name: Convert container to template
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    state: template

- name: Convert container to template (stop container if running)
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    state: template
    force: true

- name: Remove container
  community.general.proxmox:
    vmid: 100
    api_user: root@pam
    api_password: 1q2w3e
    api_host: node1
    state: absent

