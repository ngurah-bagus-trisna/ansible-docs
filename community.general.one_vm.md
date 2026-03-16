> MODULE [1mcommunity.general.one_vm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/one_vm.py)

  Manages OpenNebula instances.

[1mOPTIONS[0m (red indicates it is required):

   api_password  Password of the user to login into OpenNebula RPC
                 server. If not set then the value of the
                 `ONE_PASSWORD' environment variable is used. if both
                 `api_username' or `api_password' are not set, then it
                 will try authenticate with ONE auth file. Default
                 path is `~/.one/one_auth'.
                 Set environment variable `ONE_AUTH' to override this
                 path.
        default: null
        type: str

   api_url  URL of the OpenNebula RPC server.
            It is recommended to use HTTPS so that the
            username/password are not transferred over the network
            unencrypted.
            If not set then the value of the `ONE_URL' environment
            variable is used.
        default: null
        type: str

   api_username  Name of the user to login into the OpenNebula RPC
                 server. If not set then the value of the
                 `ONE_USERNAME' environment variable is used.
        default: null
        type: str

   attributes  A dictionary of key/value attributes to add to new
               instances, or for setting `state' of instances with
               these attributes.
               Keys are case insensitive and OpenNebula automatically
               converts them to upper case.
               Be aware `NAME' is a special attribute which sets the
               name of the VM when it is deployed.
               `#' character(s) can be appended to the `NAME' and the
               module will automatically add indexes to the names of
               VMs.
               For example: `NAME: foo-###' would create VMs with
               names `foo-000', `foo-001',...
               When used with `count_attributes' and `exact_count' the
               module will match the base name without the index part.
        default: {}
        type: dict

   count   Number of instances to launch.
        default: 1
        type: int

   count_attributes  A dictionary of key/value attributes that can
                     only be used with `exact_count' to determine how
                     many nodes based on a specific attributes
                     criteria should be deployed. This can be
                     expressed in multiple ways and is shown in the
                     EXAMPLES section.
        default: null
        type: dict

   count_labels  A list of labels that can only be used with
                 `exact_count' to determine how many nodes based on a
                 specific labels criteria should be deployed. This can
                 be expressed in multiple ways and is shown in the
                 EXAMPLES section.
        default: null
        elements: str
        type: list

   cpu     Percentage of CPU divided by 100 required for the new
           instance. Half a processor is written 0.5.
        default: null
        type: float

   datastore_id  Name of Datastore to use to create a new instance.
        default: null
        type: int

   datastore_name  Name of Datastore to use to create a new instance.
        default: null
        type: str

   disk_saveas  Creates an image from a VM disk.
                It is a dictionary where you have to specify `name' of
                the new image.
                Optionally you can specify `disk_id' of the disk you
                want to save. By default `disk_id' is 0.
                [1mNOTE:[0m This operation will only be performed on
                the first VM (if more than one VM ID is passed) and
                the VM has to be in the `poweredoff' state.
                Also this operation will fail if an image with
                specified `name' already exists.
        default: null
        type: dict

   disk_size  The size of the disk created for new instances (in MB,
              GB, TB,...).
              [1mNOTE:[0m If The Template hats Multiple Disks the
              Order of the Sizes is matched against the order
              specified in `template_id'/`template_name'.
        default: null
        elements: str
        type: list

   exact_count  Indicates how many instances that match
                `count_attributes' and `count_labels' parameters
                should be deployed. Instances are either created or
                terminated based on this value.
                [1mNOTE:[0m Instances with the least IDs will be
                terminated first.
        default: null
        type: int

   group_id  ID of the group which will be set as the group of the
             instance.
        default: null
        type: int

   hard    Reboot, power-off or terminate instances `hard'.
        default: false
        type: bool

   instance_ids  A list of instance IDs used for states: `absent',
                 `running', `rebooted', `poweredoff'.
        aliases: [ids]
        default: null
        elements: int
        type: list

   labels  A list of labels to associate with new instances, or for
           setting `state' of instances with these labels.
        default: []
        elements: str
        type: list

   memory  The size of the memory for new instances (in MB, GB, ..).
        default: null
        type: str

   mode    Set permission mode of the instance in octet format, for
           example `0600' to give owner `use' and `manage' and nothing
           to group and others.
        default: null
        type: str

   networks  A list of dictionaries with network parameters. See
             examples for more details.
        default: []
        elements: dict
        type: list

   owner_id  ID of the user which will be set as the owner of the
             instance.
        default: null
        type: int

   persistent  Create a private persistent copy of the template plus
               any image defined in DISK, and instantiate that copy.
        default: false
        type: bool

   state   `present' - create instances from a template specified with
           `template_id'/`template_name'.
           `running' - run instances.
           `poweredoff' - power-off instances.
           `rebooted' - reboot instances.
           `absent' - terminate instances.
        choices: [present, absent, running, rebooted, poweredoff]
        default: present
        type: str

   template_id  ID of a VM template to use to create a new instance.
        default: null
        type: int

   template_name  Name of VM template to use to create a new instance.
        default: null
        type: str

   updateconf  When `instance_ids' is provided, updates running VMs
               with the `updateconf' API call.
               When new VMs are being created, emulates the
               `updateconf' API call using direct template merge.
               Allows for complete modifications of the `CONTEXT'
               attribute.
        default: null
        type: dict

   vcpu    Number of CPUs (cores) new VM will have.
        default: null
        type: int

   vm_start_on_hold  Set to true to put vm on hold while creating.
        default: false
        type: bool

   wait    Wait for the instance to reach its desired state before
           returning. Keep in mind if you are waiting for instance to
           be in running state it does not mean that you will be able
           to SSH on that machine only that boot process have started
           on that instance. See the example using the
           ansible.builtin.wait_for module for details.
        default: true
        type: bool

   wait_timeout  How long before wait gives up, in seconds.
        default: 300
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

[1mREQUIREMENTS:[0m  pyone


[1mAUTHOR[0m: Milan Ilic (@ilicmilan), Jan Meerkamp (@meerkampdvv)

[1mEXAMPLES:[0m
- name: Create a new instance
  community.general.one_vm:
    template_id: 90
  register: result

- name: Print VM properties
  ansible.builtin.debug:
    msg: result

- name: Deploy a new VM on hold
  community.general.one_vm:
    template_name: 'app1_template'
    vm_start_on_hold: 'True'

- name: Deploy a new VM and set its name to 'foo'
  community.general.one_vm:
    template_name: 'app1_template'
    attributes:
      name: foo

- name: Deploy a new VM and set its group_id and mode
  community.general.one_vm:
    template_id: 90
    group_id: 16
    mode: 660

- name: Deploy a new VM  as persistent
  community.general.one_vm:
    template_id: 90
    persistent: true

- name: Change VM's permissions to 640
  community.general.one_vm:
    instance_ids: 5
    mode: 640

- name: Deploy 2 new instances and set memory, vcpu, disk_size and 3 networks
  community.general.one_vm:
    template_id: 15
    disk_size: 35.2 GB
    memory: 4 GB
    vcpu: 4
    count: 2
    networks:
      - NETWORK_ID: 27
      - NETWORK: "default-network"
        NETWORK_UNAME: "app-user"
        SECURITY_GROUPS: "120,124"
      - NETWORK_ID: 27
        SECURITY_GROUPS: "10"

- name: Deploy a new instance which uses a Template with two Disks
  community.general.one_vm:
    template_id: 42
    disk_size:
      - 35.2 GB
      - 50 GB
    memory: 4 GB
    vcpu: 4
    count: 1
    networks:
      - NETWORK_ID: 27

- name: "Deploy an new instance with attribute 'bar: bar1' and set its name to 'foo'"
  community.general.one_vm:
    template_id: 53
    attributes:
      name: foo
      bar: bar1

- name: "Enforce that 2 instances with attributes 'foo1: app1' and 'foo2: app2' are deployed"
  community.general.one_vm:
    template_id: 53
    attributes:
      foo1: app1
      foo2: app2
    exact_count: 2
    count_attributes:
      foo1: app1
      foo2: app2

- name: Enforce that 4 instances with an attribute 'bar' are deployed
  community.general.one_vm:
    template_id: 53
    attributes:
      name: app
      bar: bar2
    exact_count: 4
    count_attributes:
      bar:

# Deploy 2 new instances with attribute 'foo: bar' and labels 'app1' and 'app2' and names in format 'fooapp-##'
# Names will be: fooapp-00 and fooapp-01
- name: Deploy 2 new instances
  community.general.one_vm:
    template_id: 53
    attributes:
      name: fooapp-##
      foo: bar
    labels:
      - app1
      - app2
    count: 2

# Deploy 2 new instances with attribute 'app: app1' and names in format 'fooapp-###'
# Names will be: fooapp-002 and fooapp-003
- name: Deploy 2 new instances
  community.general.one_vm:
    template_id: 53
    attributes:
      name: fooapp-###
      app: app1
    count: 2

# Reboot all instances with name in format 'fooapp-#'
# Instances 'fooapp-00', 'fooapp-01', 'fooapp-002' and 'fooapp-003' will be rebooted
- name: Reboot all instances with names in a certain format
  community.general.one_vm:
    attributes:
      name: fooapp-#
    state: rebooted

# Enforce that only 1 instance with name in format 'fooapp-#' is deployed
# The task will delete oldest instances, so only the 'fooapp-003' will remain
- name: Enforce that only 1 instance with name in a certain format is deployed
  community.general.one_vm:
    template_id: 53
    exact_count: 1
    count_attributes:
      name: fooapp-#

- name: Deploy an new instance with a network
  community.general.one_vm:
    template_id: 53
    networks:
      - NETWORK_ID: 27
  register: vm

- name: Wait for SSH to come up
  ansible.builtin.wait_for:
    port: 22
    host: '{{ vm.instances[0].networks[0].ip }}'

- name: Terminate VMs by ids
  community.general.one_vm:
    instance_ids:
      - 153
      - 160
    state: absent

- name: Reboot all VMs that have labels 'foo' and 'app1'
  community.general.one_vm:
    labels:
      - foo
      - app1
    state: rebooted

- name: "Fetch all VMs that have name 'foo' and attribute 'app: bar'"
  community.general.one_vm:
    attributes:
      name: foo
      app: bar
  register: results

- name: Deploy 2 new instances with labels 'foo1' and 'foo2'
  community.general.one_vm:
    template_name: app_template
    labels:
      - foo1
      - foo2
    count: 2

- name: Enforce that only 1 instance with label 'foo1' will be running
  community.general.one_vm:
    template_name: app_template
    labels:
      - foo1
    exact_count: 1
    count_labels:
      - foo1

- name: Terminate all instances that have attribute foo
  community.general.one_vm:
    template_id: 53
    exact_count: 0
    count_attributes:
      foo:

- name: "Power-off the VM and save VM's disk with id=0 to the image with name 'foo-image'"
  community.general.one_vm:
    instance_ids: 351
    state: poweredoff
    disk_saveas:
      name: foo-image

- name: "Save VM's disk with id=1 to the image with name 'bar-image'"
  community.general.one_vm:
    instance_ids: 351
    disk_saveas:
      name: bar-image
      disk_id: 1

- name: "Deploy 2 new instances with a custom 'start script'"
  community.general.one_vm:
    template_name: app_template
    count: 2
    updateconf:
      CONTEXT:
        START_SCRIPT: ip r r 169.254.16.86/32 dev eth0

- name: "Add a custom 'start script' to a running VM"
  community.general.one_vm:
    instance_ids: 351
    updateconf:
      CONTEXT:
        START_SCRIPT: ip r r 169.254.16.86/32 dev eth0

- name: "Update SSH public keys inside the VM's context"
  community.general.one_vm:
    instance_ids: 351
    updateconf:
      CONTEXT:
        SSH_PUBLIC_KEY: |-
          ssh-rsa ...
          ssh-ed25519 ...

[1mRETURN VALUES:[0m

   instances  A list of instances info whose state is changed or which
              are fetched with `instance_ids' option.
        returned: success
        type: complex
        contains:

           attributes  A dictionary of key/values attributes that are
                       associated with the instance.
          sample:
            HYPERVISOR: kvm
            LOGO: images/logos/centos.png
            TE_GALAXY: bar
            USER_INPUTS: null
          type: dict

           cpu  Percentage of CPU divided by 100.
          sample: 0.2
          type: float

           disk_size  The size of the disk in MB.
          sample: 20480 MB
          type: str

           group_id  Vm's group ID.
          sample: 1
          type: int

           group_name  Vm's group name.
          sample: one-users
          type: str

           labels  A list of string labels that are associated with
                   the instance.
          sample: [foo, spec-label]
          type: list

           lcm_state  Lcm state of an instance that is only relevant
                      when the state is ACTIVE.
          sample: RUNNING
          type: str

           memory  The size of the memory in MB.
          sample: 4096 MB
          type: str

           mode  Vm's mode.
          returned: success
          sample: 660
          type: str

           networks  A list of dictionaries with info about IP, NAME,
                     MAC, SECURITY_GROUPS for each NIC.
          sample: [{ip: 10.120.5.33, mac: '02:00:0a:78:05:21', name: default-test-private, security_groups: '0,10'},
            {ip: 10.120.5.34, mac: '02:00:0a:78:05:22', name: default-test-private, security_groups: '0'}]
          type: list

           owner_id  Vm's owner ID.
          sample: 143
          type: int

           owner_name  Vm's owner name.
          sample: app-user
          type: str

           state  State of an instance.
          sample: ACTIVE
          type: str

           template_id  Vm's template ID.
          sample: 153
          type: int

           updateconf  A dictionary of key/values attributes that are
                       set with the updateconf API call.
          sample:
            CONTEXT:
              SSH_PUBLIC_KEY: ssh-rsa ...\nssh-ed25519 ...
              START_SCRIPT: ip r r 169.254.16.86/32 dev eth0
            OS:
              ARCH: x86_64
          type: dict
          added in: version 6.3.0 of community.general

           uptime_h  Uptime of the instance in hours.
          sample: 35
          type: int

           vcpu  Number of CPUs (cores).
          sample: 2
          type: int

           vm_id  Vm ID.
          sample: 153
          type: int

           vm_name  Vm name.
          sample: foo
          type: str

   instances_ids  A list of instances IDs whose state is changed or
                  which are fetched with `instance_ids' option.
        returned: success
        sample: [1234, 1235]
        type: list

   tagged_instances  A list of instances info based on a specific
                     attributes and/or labels that are specified with
                     `count_attributes' and `count_labels' options.
        returned: success
        type: complex
        contains:

           attributes  A dictionary of key/values attributes that are
                       associated with the instance.
          sample:
            HYPERVISOR: kvm
            LOGO: images/logos/centos.png
            TE_GALAXY: bar
            USER_INPUTS: null
          type: dict

           cpu  Percentage of CPU divided by 100.
          sample: 0.2
          type: float

           disk_size  The size of the disk in MB.
          sample: [20480 MB, 10240 MB]
          type: list

           group_id  Vm's group ID.
          sample: 1
          type: int

           group_name  Vm's group name.
          sample: one-users
          type: str

           labels  A list of string labels that are associated with
                   the instance.
          sample: [foo, spec-label]
          type: list

           lcm_state  Lcm state of an instance that is only relevant
                      when the state is ACTIVE.
          sample: RUNNING
          type: str

           memory  The size of the memory in MB.
          sample: 4096 MB
          type: str

           mode  Vm's mode.
          returned: success
          sample: 660
          type: str

           networks  A list of dictionaries with info about IP, NAME,
                     MAC, SECURITY_GROUPS for each NIC.
          sample: [{ip: 10.120.5.33, mac: '02:00:0a:78:05:21', name: default-test-private, security_groups: '0,10'},
            {ip: 10.120.5.34, mac: '02:00:0a:78:05:22', name: default-test-private, security_groups: '0'}]
          type: list

           owner_id  Vm's user ID.
          sample: 143
          type: int

           owner_name  Vm's user name.
          sample: app-user
          type: str

           state  State of an instance.
          sample: ACTIVE
          type: str

           template_id  Vm's template ID.
          sample: 153
          type: int

           updateconf  A dictionary of key/values attributes that are
                       set with the updateconf API call.
          sample:
            CONTEXT:
              SSH_PUBLIC_KEY: ssh-rsa ...\nssh-ed25519 ...
              START_SCRIPT: ip r r 169.254.16.86/32 dev eth0
            OS:
              ARCH: x86_64
          type: dict
          added in: version 6.3.0 of community.general

           uptime_h  Uptime of the instance in hours.
          sample: 35
          type: int

           vcpu  Number of CPUs (cores).
          sample: 2
          type: int

           vm_id  Vm ID.
          sample: 153
          type: int

           vm_name  Vm name.
          sample: foo
          type: str

