> MODULE [1mcommunity.general.lxc_container[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lxc_container.py)

  Management of LXC containers.

[1mOPTIONS[0m (red indicates it is required):

   archive  Create an archive of a container.
            This will create a tarball of the running container.
        default: false
        type: bool

   archive_compression  Type of compression to use when creating an
                        archive of a running container.
        choices: [gzip, bzip2, none]
        default: gzip
        type: str

   archive_path  Path the save the archived container.
                 If the path does not exist the archive method will
                 attempt to create it.
        default: null
        type: path

   backing_store  Backend storage type for the container.
        choices: [dir, lvm, loop, btrfs, overlayfs, zfs]
        default: dir
        type: str

   clone_name  Name of the new cloned server.
               This is only used when state is clone.
        default: null
        type: str

   clone_snapshot  Create a snapshot a container when cloning.
                   This is not supported by all container storage
                   backends.
                   Enabling this may fail if the backing store does
                   not support snapshots.
        default: false
        type: bool

   config  Path to the LXC configuration file.
        default: null
        type: path

   container_command  Run a command within a container.
        default: null
        type: str

   container_config  A list of `key=value' options to use when
                     configuring a container.
        default: null
        elements: str
        type: list

   container_log  Enable a container log for host actions to the
                  container.
        default: false
        type: bool

   container_log_level  Set the log level for a container where
                        `container_log' was set.
        choices: [Info, info, INFO, Error, error, ERROR, Debug, debug, DEBUG]
        default: INFO
        type: str

   directory  Place rootfs directory under DIR.
        default: null
        type: path

   fs_size  File system Size.
        default: 5G
        type: str

   fs_type  Create fstype TYPE.
        default: ext4
        type: str

   lv_name  Name of the logical volume, defaults to the container
            name.
            If not specified, it defaults to `CONTAINER_NAME'.
        default: null
        type: str

   lxc_path  Place container under `PATH'.
        default: null
        type: path

   [1mname[0m    Name of a container.
        type: str

   state   Define the state of a container.
           If you clone a container using `clone_name' the newly
           cloned container created in a stopped state.
           The running container will be stopped while the clone
           operation is happening and upon completion of the clone the
           original container state will be restored.
        choices: [started, stopped, restarted, absent, frozen, clone]
        default: started
        type: str

   template  Name of the template to use within an LXC create.
        default: ubuntu
        type: str

   template_options  Template options when building the container.
        default: null
        type: str

   thinpool  Use LVM thin pool called TP.
        default: null
        type: str

   vg_name  If backend store is lvm, specify the name of the volume
            group.
        default: lxc
        type: str

   zfs_root  Create zfs under given zfsroot.
        default: null
        type: str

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
      * Containers must have a unique name. If you attempt to
        create a container with a name that already exists in
        the users namespace the module will simply return as
        "unchanged".
      * The `container_command' can be used with any state
        except `absent'. If used with state `stopped' the
        container will be `started', the command executed, and
        then the container `stopped' again. Likewise if
        `state=stopped' and the container does not exist it will
        be first created, `started', the command executed, and
        then `stopped'. If you use a `|' in the variable you can
        use common script formatting within the variable itself.
        The `container_command' option will always execute as
        `bash'. When using `container_command', a log file is
        created in the `/tmp/' directory which contains both
        `stdout' and `stderr' of any command executed.
      * If `archive=true' the system will attempt to create a
        compressed tarball of the running container. The
        `archive' option supports LVM backed containers and will
        create a snapshot of the running container when creating
        the archive.
      * If your distro does not have a package for
        `python3-lxc', which is a requirement for this module,
        it can be installed from source at
        https://github.com/lxc/python3-lxc or installed using
        `pip install lxc'.

[1mREQUIREMENTS:[0m  lxc >= 2.0 # OS package, python3 >= 3.5 # OS
        Package, python3-lxc # OS Package


[1mAUTHOR[0m: Kevin Carter (@cloudnull)

[1mEXAMPLES:[0m
- name: Create a started container
  community.general.lxc_container:
    name: test-container-started
    container_log: true
    template: ubuntu
    state: started
    template_options: --release trusty

- name: Create a stopped container
  community.general.lxc_container:
    name: test-container-stopped
    container_log: true
    template: ubuntu
    state: stopped
    template_options: --release trusty

- name: Create a frozen container
  community.general.lxc_container:
    name: test-container-frozen
    container_log: true
    template: ubuntu
    state: frozen
    template_options: --release trusty
    container_command: |
      echo 'hello world.' | tee /opt/started-frozen

# Create filesystem container, configure it, and archive it, and start it.
- name: Create filesystem container
  community.general.lxc_container:
    name: test-container-config
    backing_store: dir
    container_log: true
    template: ubuntu
    state: started
    archive: true
    archive_compression: none
    container_config:
      - "lxc.aa_profile=unconfined"
      - "lxc.cgroup.devices.allow=a *:* rmw"
    template_options: --release trusty

# Create an lvm container, run a complex command in it, add additional
# configuration to it, create an archive of it, and finally leave the container
# in a frozen state. The container archive will be compressed using bzip2
- name: Create a frozen lvm container
  community.general.lxc_container:
    name: test-container-lvm
    container_log: true
    template: ubuntu
    state: frozen
    backing_store: lvm
    template_options: --release trusty
    container_command: |
      apt-get update
      apt-get install -y vim lxc-dev
      echo 'hello world.' | tee /opt/started
      if [[ -f "/opt/started" ]]; then
          echo 'hello world.' | tee /opt/found-started
      fi
    container_config:
      - "lxc.aa_profile=unconfined"
      - "lxc.cgroup.devices.allow=a *:* rmw"
    archive: true
    archive_compression: bzip2
  register: lvm_container_info

- name: Debug info on container "test-container-lvm"
  ansible.builtin.debug:
    var: lvm_container_info

- name: Run a command in a container and ensure it is in a "stopped" state.
  community.general.lxc_container:
    name: test-container-started
    state: stopped
    container_command: |
      echo 'hello world.' | tee /opt/stopped

- name: Run a command in a container and ensure it is in a "frozen" state.
  community.general.lxc_container:
    name: test-container-stopped
    state: frozen
    container_command: |
      echo 'hello world.' | tee /opt/frozen

- name: Start a container
  community.general.lxc_container:
    name: test-container-stopped
    state: started

- name: Run a command in a container and then restart it
  community.general.lxc_container:
    name: test-container-started
    state: restarted
    container_command: |
      echo 'hello world.' | tee /opt/restarted

- name: Run a complex command within a "running" container
  community.general.lxc_container:
    name: test-container-started
    container_command: |
      apt-get update
      apt-get install -y curl wget vim apache2
      echo 'hello world.' | tee /opt/started
      if [[ -f "/opt/started" ]]; then
          echo 'hello world.' | tee /opt/found-started
      fi

# Create an archive of an existing container, save the archive to a defined
# path and then destroy it.
- name: Archive container
  community.general.lxc_container:
    name: test-container-started
    state: absent
    archive: true
    archive_path: /opt/archives

# Create a container using overlayfs, create an archive of it, create a
# snapshot clone of the container and and finally leave the container
# in a frozen state. The container archive will be compressed using gzip.
- name: Create an overlayfs container archive and clone it
  community.general.lxc_container:
    name: test-container-overlayfs
    container_log: true
    template: ubuntu
    state: started
    backing_store: overlayfs
    template_options: --release trusty
    clone_snapshot: true
    clone_name: test-container-overlayfs-clone-snapshot
    archive: true
    archive_compression: gzip
  register: clone_container_info

- name: Debug info on container "test-container"
  ansible.builtin.debug:
    var: clone_container_info

- name: Clone a container using snapshot
  community.general.lxc_container:
    name: test-container-overlayfs-clone-snapshot
    backing_store: overlayfs
    clone_name: test-container-overlayfs-clone-snapshot2
    clone_snapshot: true

- name: Create a new container and clone it
  community.general.lxc_container:
    name: test-container-new-archive
    backing_store: dir
    clone_name: test-container-new-archive-clone

- name: Archive and clone a container then destroy it
  community.general.lxc_container:
    name: test-container-new-archive
    state: absent
    clone_name: test-container-new-archive-destroyed-clone
    archive: true
    archive_compression: gzip

- name: Start a cloned container.
  community.general.lxc_container:
    name: test-container-new-archive-destroyed-clone
    state: started

- name: Destroy a container
  community.general.lxc_container:
    name: '{{ item }}'
    state: absent
  with_items:
    - test-container-stopped
    - test-container-started
    - test-container-frozen
    - test-container-lvm
    - test-container-config
    - test-container-overlayfs
    - test-container-overlayfs-clone
    - test-container-overlayfs-clone-snapshot
    - test-container-overlayfs-clone-snapshot2
    - test-container-new-archive
    - test-container-new-archive-clone
    - test-container-new-archive-destroyed-clone

[1mRETURN VALUES:[0m

   lxc_container  Container information.
        returned: success
        type: complex
        contains:

           archive  Resulting state of the container.
          returned: success, when archive is true
          sample: /tmp/test-container-config.tar
          type: str

           clone  If the container was cloned.
          returned: success, when clone_name is specified
          sample: true
          type: bool

           init_pid  Pid of the LXC init process.
          returned: success
          sample: 19786
          type: int

           interfaces  List of the container's network interfaces.
          returned: success
          sample: [eth0, lo]
          type: list

           ips  List of IPs.
          returned: success
          sample: [10.0.3.3]
          type: list

           name  Name of the LXC container.
          returned: success
          sample: test_host
          type: str

           state  Resulting state of the container.
          returned: success
          sample: running
          type: str

