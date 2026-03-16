> MODULE [1mcommunity.general.ali_instance[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ali_instance.py)

  Create, start, stop, restart, modify or terminate ECS instances.
  Add or remove ecs instances to/from security group.

[1mOPTIONS[0m (red indicates it is required):

   alicloud_access_key  Alibaba Cloud access key. If not set then the
                        value of environment variable
                        `ALICLOUD_ACCESS_KEY',
                        `ALICLOUD_ACCESS_KEY_ID' will be used instead.
        aliases: [access_key_id, access_key]
        default: null
        type: str

   alicloud_assume_role  If provided with a role ARN, Ansible will
                         attempt to assume this role using the
                         supplied credentials.
                         The nested assume_role block supports
                         `alicloud_assume_role_arn',
                         `alicloud_assume_role_session_name',
                         `alicloud_assume_role_session_expiration' and
                         `alicloud_assume_role_policy'.
        aliases: [assume_role]
        default: null
        type: dict

   alicloud_assume_role_arn  The Alibaba Cloud `role_arn'. The ARN of
                             the role to assume. If ARN is set to an
                             empty string, it does not perform role
                             switching. It supports environment
                             variable `ALICLOUD_ASSUME_ROLE_ARN'.
                             ansible will execute with provided
                             credentials.
        aliases: [assume_role_arn]
        default: null
        type: str

   alicloud_assume_role_session_expiration  The Alibaba Cloud
                                            `session_expiration'. The
                                            time after which the
                                            established session for
                                            assuming role expires.
                                            Valid value range 900-3600
                                            seconds. Default to 3600
                                            (in this case Alicloud use
                                            own default value). It
                                            supports environment
                                            variable
                                            `ALICLOUD_ASSUME_ROLE_SESSION_EXPIRATION'.
        aliases: [assume_role_session_expiration]
        default: null
        type: int

   alicloud_assume_role_session_name  The Alibaba Cloud session_name.
                                      The session name to use when
                                      assuming the role. If omitted,
                                      'ansible' is passed to the
                                      AssumeRole call as session name.
                                      It supports environment variable
                                      `ALICLOUD_ASSUME_ROLE_SESSION_NAME'.
        aliases: [assume_role_session_name]
        default: null
        type: str

   [1malicloud_region[0m  The Alibaba Cloud region to use. If not specified
                    then the value of environment variable
                    `ALICLOUD_REGION', `ALICLOUD_REGION_ID' will be
                    used instead.
        aliases: [region, region_id]
        type: str

   alicloud_secret_key  Alibaba Cloud secret key. If not set then the
                        value of environment variable
                        `ALICLOUD_SECRET_KEY',
                        `ALICLOUD_SECRET_ACCESS_KEY' will be used
                        instead.
        aliases: [secret_access_key, secret_key]
        default: null
        type: str

   alicloud_security_token  The Alibaba Cloud security token. If not
                            specified then the value of environment
                            variable `ALICLOUD_SECURITY_TOKEN' will be
                            used instead.
        aliases: [security_token]
        default: null
        type: str

   allocate_public_ip  Whether allocate a public IP for the new
                       instance.
        aliases: [assign_public_ip]
        default: false
        type: bool

   auto_renew  Whether automate renew the charge of the instance.
        default: false
        type: bool

   auto_renew_period  The duration of the automatic renew the charge
                      of the instance. Required when
                      `auto_renew=true'.
        choices: [1, 2, 3, 6, 12]
        default: null
        type: int

   availability_zone  Aliyun availability zone ID in which to launch
                      the instance. If it is not specified, it will be
                      allocated by system automatically.
        aliases: [alicloud_zone, zone_id]
        default: null
        type: str

   count   The number of the new instance. An integer value which
           indicates how many instances that match `count_tag' should
           be running. Instances are either created or terminated
           based on this value.
        default: 1
        type: int

   count_tag  `count' determines how many instances based on a
              specific tag criteria should be present. This can be
              expressed in multiple ways and is shown in the EXAMPLES
              section. The specified count_tag must already exist or
              be passed in as the `tags' option. If it is not
              specified, it will be replaced by `instance_name'.
        default: null
        type: str

   description  The description of ECS instance, which is a string of
                2 to 256 characters. It cannot begin with `http://' or
                `https://'.
        default: null
        type: str

   dry_run  Specifies whether to send a dry-run request.
            If `dry_run=true', Only a dry-run request is sent and no
            instance is created. The system checks whether the
            required parameters are set, and validates the request
            format, service permissions, and available ECS instances.
            If the validation fails, the corresponding error code is
            returned. If the validation succeeds, the DryRunOperation
            error code is returned.
            If `dry_run=false', a request is sent. If the validation
            succeeds, the instance is created.
        default: false
        type: bool

   ecs_role_name  The RAM Role Name attached on a ECS instance for API
                  operations. You can retrieve this from the 'Access
                  Control' section of the Alibaba Cloud console.
                  If you are running Ansible from an ECS instance with
                  RAM Instance using RAM Role, Ansible will just
                  access the metadata
                  http://100.100.100.200/latest/meta-data/ram/security-credentials/<ecs_role_name>
                  to obtain the STS credential. This is a preferred
                  approach over any other when running in ECS as you
                  can avoid hard coding credentials. Instead these are
                  leased on-the-fly by Ansible which reduces the
                  chance of leakage.
        aliases: [role_name]
        default: null
        type: str

   force   Whether the current operation needs to be execute forcibly.
        default: false
        type: bool

   host_name  Instance host name. Ordered hostname is not supported.
        default: null
        type: str

   image_id  Image ID used to launch instances. Required when
             `state=present' and creating new ECS instances.
        aliases: [image]
        default: null
        type: str

   include_data_disks  Whether to change instance disks charge type
                       when changing instance charge type.
        default: true
        type: bool

   instance_charge_type  The charge type of the instance.
        choices: [PrePaid, PostPaid]
        default: PostPaid
        type: str

   instance_ids  A list of instance IDs. It is required when need to
                 operate existing instances. If it is specified,
                 `count' will lose efficacy.
        default: null
        elements: str
        type: list

   instance_name  The name of ECS instance, which is a string of 2 to
                  128 Chinese or English characters. It must begin
                  with an uppercase/lowercase letter or a Chinese
                  character and can contain numerals, `.', `_' or `-'.
                  It cannot begin with `http://' or `https://'.
        aliases: [name]
        default: null
        type: str

   instance_type  Instance type used to launch instances. Required
                  when `state=present' and creating new ECS instances.
        aliases: [type]
        default: null
        type: str

   internet_charge_type  Internet charge type of ECS instance.
        choices: [PayByBandwidth, PayByTraffic]
        default: PayByBandwidth
        type: str

   key_name  The name of key pair which is used to access ECS instance
             in SSH.
        aliases: [keypair]
        default: null
        type: str

   max_bandwidth_in  Maximum incoming bandwidth from the public
                     network, measured in Mbps (Megabits per second).
        default: 200
        type: int

   max_bandwidth_out  Maximum outgoing bandwidth to the public
                      network, measured in Mbps (Megabits per second).
                      Required when `allocate_public_ip=true'. Ignored
                      when `allocate_public_ip=false'.
        default: 0
        type: int

   password  The password to login instance. After rebooting
             instances, modified password will take effect.
        default: null
        type: str

   period  The charge duration of the instance, in months. Required
           when `instance_charge_type=PrePaid'.
           The valid value are [`1-9', `12', `24', `36'].
        default: 1
        type: int

   period_unit  The duration unit that you will buy the resource. It
                is valid when `instance_charge_type=PrePaid'.
        choices: [Month, Week]
        default: Month
        type: str

   profile  This is the Alicloud profile name as set in the shared
            credentials file. It can also be sourced from the
            `ALICLOUD_PROFILE' environment variable.
        default: null
        type: str

   purge_tags  Delete any tags not specified in the task that are on
               the instance. If `true', it means you have to specify
               all the desired tags on each task affecting an
               instance.
        default: false
        type: bool

   ram_role_name  The name of the instance RAM role.
        default: null
        type: str

   security_groups  A list of security group IDs.
        aliases: [group_ids]
        default: null
        elements: str
        type: list

   shared_credentials_file  This is the path to the shared credentials
                            file. It can also be sourced from the
                            `ALICLOUD_SHARED_CREDENTIALS_FILE'
                            environment variable.
                            If this is not set and a profile is
                            specified, `~/.aliyun/config.json' will be
                            used.
        default: null
        type: str

   spot_price_limit  The maximum hourly price for the preemptible
                     instance. This parameter supports a maximum of
                     three decimal places and takes effect when the
                     SpotStrategy parameter is set to
                     SpotWithPriceLimit.
        default: null
        type: float

   spot_strategy  The bidding mode of the pay-as-you-go instance. This
                  parameter is valid when
                  `instance_charge_type=PostPaid'.
        choices: [NoSpot, SpotWithPriceLimit, SpotAsPriceGo]
        default: NoSpot
        type: str

   state   The state of the instance after operating.
        choices: [present, running, stopped, restarted, absent]
        default: present
        type: str

   system_disk_category  Category of the system disk.
        choices: [cloud_efficiency, cloud_ssd]
        default: cloud_efficiency
        type: str

   system_disk_description  Description of the system disk.
        default: null
        type: str

   system_disk_name  Name of the system disk.
        default: null
        type: str

   system_disk_size  Size of the system disk, in GB. The valid values
                     are `40'~`500'.
        default: 40
        type: int

   tags    A hash/dictionaries of instance tags, to add to the new
           instance or for starting/stopping instance by tag.
           `{"key":"value"}'.
        aliases: [instance_tags]
        default: null
        type: dict

   unique_suffix  Specifies whether to add sequential suffixes to the
                  host_name. The sequential suffix ranges from 001 to
                  999.
        default: false
        type: bool

   user_data  User-defined data to customize the startup behaviors of
              an ECS instance and to pass data into an ECS instance.
              It only will take effect when launching the new ECS
              instances.
        default: null
        type: str

   vswitch_id  The subnet ID in which to launch the instances (VPC).
        aliases: [subnet_id]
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
      * If parameters are not set within the module, the
        following environment variables can be used in
        decreasing order of precedence `ALICLOUD_ACCESS_KEY' or
        `ALICLOUD_ACCESS_KEY_ID', `ALICLOUD_SECRET_KEY' or
        `ALICLOUD_SECRET_ACCESS_KEY', `ALICLOUD_REGION' or
        `ALICLOUD_REGION_ID', `ALICLOUD_SECURITY_TOKEN',
        `ALICLOUD_ECS_ROLE_NAME',
        `ALICLOUD_SHARED_CREDENTIALS_FILE', `ALICLOUD_PROFILE',
        `ALICLOUD_ASSUME_ROLE_ARN',
        `ALICLOUD_ASSUME_ROLE_SESSION_NAME',
        `ALICLOUD_ASSUME_ROLE_SESSION_EXPIRATION'.
      * `ALICLOUD_REGION' or `ALICLOUD_REGION_ID' can be
        typically be used to specify the Alicloud region, when
        required, but this can also be configured in the
        footmark config file.

[1mREQUIREMENTS:[0m  Python >= 3.6, footmark >= 1.19.0


[1mAUTHOR[0m: He Guimin (@xiaozhu36)

[1mEXAMPLES:[0m
# basic provisioning example vpc network
- name: Basic provisioning example
  hosts: localhost
  vars:
    alicloud_access_key: <your-alicloud-access-key-id>
    alicloud_secret_key: <your-alicloud-access-secret-key>
    alicloud_region: cn-beijing
    image: ubuntu1404_64_40G_cloudinit_20160727.raw
    instance_type: ecs.n4.small
    vswitch_id: vsw-abcd1234
    assign_public_ip: true
    max_bandwidth_out: 10
    host_name: myhost
    password: mypassword
    system_disk_category: cloud_efficiency
    system_disk_size: 100
    internet_charge_type: PayByBandwidth
    security_groups: ["sg-f2rwnfh23r"]

    instance_ids: ["i-abcd12346", "i-abcd12345"]
    force: true

  tasks:
    - name: Launch ECS instance in VPC network
      community.general.ali_instance:
        alicloud_access_key: '{{ alicloud_access_key }}'
        alicloud_secret_key: '{{ alicloud_secret_key }}'
        alicloud_region: '{{ alicloud_region }}'
        image: '{{ image }}'
        system_disk_category: '{{ system_disk_category }}'
        system_disk_size: '{{ system_disk_size }}'
        instance_type: '{{ instance_type }}'
        vswitch_id: '{{ vswitch_id }}'
        assign_public_ip: '{{ assign_public_ip }}'
        internet_charge_type: '{{ internet_charge_type }}'
        max_bandwidth_out: '{{ max_bandwidth_out }}'
        tags:
          Name: created_one
        host_name: '{{ host_name }}'
        password: '{{ password }}'

    - name: With count and count_tag to create a number of instances
      community.general.ali_instance:
        alicloud_access_key: '{{ alicloud_access_key }}'
        alicloud_secret_key: '{{ alicloud_secret_key }}'
        alicloud_region: '{{ alicloud_region }}'
        image: '{{ image }}'
        system_disk_category: '{{ system_disk_category }}'
        system_disk_size: '{{ system_disk_size }}'
        instance_type: '{{ instance_type }}'
        assign_public_ip: '{{ assign_public_ip }}'
        security_groups: '{{ security_groups }}'
        internet_charge_type: '{{ internet_charge_type }}'
        max_bandwidth_out: '{{ max_bandwidth_out }}'
        tags:
          Name: created_one
          Version: 0.1
        count: 2
        count_tag:
          Name: created_one
        host_name: '{{ host_name }}'
        password: '{{ password }}'

    - name: Start instance
      community.general.ali_instance:
        alicloud_access_key: '{{ alicloud_access_key }}'
        alicloud_secret_key: '{{ alicloud_secret_key }}'
        alicloud_region: '{{ alicloud_region }}'
        instance_ids: '{{ instance_ids }}'
        state: 'running'

    - name: Reboot instance forcibly
      ecs:
        alicloud_access_key: '{{ alicloud_access_key }}'
        alicloud_secret_key: '{{ alicloud_secret_key }}'
        alicloud_region: '{{ alicloud_region }}'
        instance_ids: '{{ instance_ids }}'
        state: 'restarted'
        force: '{{ force }}'

    - name: Add instances to an security group
      ecs:
        alicloud_access_key: '{{ alicloud_access_key }}'
        alicloud_secret_key: '{{ alicloud_secret_key }}'
        alicloud_region: '{{ alicloud_region }}'
        instance_ids: '{{ instance_ids }}'
        security_groups: '{{ security_groups }}'

[1mRETURN VALUES:[0m

   ids     List of ECS instance IDs.
        returned: always
        sample: [i-12345er, i-3245fs]
        type: list

   instances  List of ECS instances.
        returned: always
        type: complex
        contains:

           availability_zone  The availability zone of the instance is
                              in.
          returned: always
          sample: cn-beijing-a
          type: str

           block_device_mappings  Any block device mapping entries for
                                  the instance.
          returned: always
          type: complex
          contains:

             attach_time  The time stamp when the attachment
                          initiated.
            returned: always
            sample: '2018-06-25T04:08:26Z'
            type: str

             delete_on_termination  Indicates whether the volume is
                                    deleted on instance termination.
            returned: always
            sample: true
            type: bool

             device_name  The device name exposed to the instance.
            returned: always
            sample: /dev/xvda
            type: str

             status  The attachment state.
            returned: always
            sample: in_use
            type: str

             volume_id  The ID of the cloud disk.
            returned: always
            sample: d-2zei53pjsi117y6gf9t6
            type: str

           cpu  The CPU core count of the instance.
          returned: always
          sample: 4
          type: int

           creation_time  The time the instance was created.
          returned: always
          sample: 2018-06-25T04:08Z
          type: str

           description  The instance description.
          returned: always
          sample: my ansible instance
          type: str

           eip  The attribution of EIP associated with the instance.
          returned: always
          type: complex
          contains:

             allocation_id  The ID of the EIP.
            returned: always
            sample: eip-12345
            type: str

             internet_charge_type  The internet charge type of the
                                   EIP.
            returned: always
            sample: paybybandwidth
            type: str

             ip_address  EIP address.
            returned: always
            sample: 42.10.2.2
            type: str

           expired_time  The time the instance will expire.
          returned: always
          sample: 2099-12-31T15:59Z
          type: str

           gpu  The attribution of instance GPU.
          returned: always
          type: complex
          contains:

             amount  The count of the GPU.
            returned: always
            sample: 0
            type: int

             spec  The specification of the GPU.
            returned: always
            sample: ''
            type: str

           host_name  The host name of the instance.
          returned: always
          sample: iZ2zewaoZ
          type: str

           id  Alias of instance_id.
          returned: always
          sample: i-abc12345
          type: str

           image_id  The ID of the image used to launch the instance.
          returned: always
          sample: m-0011223344
          type: str

           inner_ip_address  The inner IPv4 address of the classic
                             instance.
          returned: always
          sample: 10.0.0.2
          type: str

           instance_charge_type  The instance charge type.
          returned: always
          sample: PostPaid
          type: str

           instance_id  ECS instance resource ID.
          returned: always
          sample: i-abc12345
          type: str

           instance_name  The name of the instance.
          returned: always
          sample: my-ecs
          type: str

           instance_type  The instance type of the running instance.
          returned: always
          sample: ecs.sn1ne.xlarge
          type: str

           instance_type_family  The instance type family of the
                                 instance belongs.
          returned: always
          sample: ecs.sn1ne
          type: str

           internet_charge_type  The billing method of the network
                                 bandwidth.
          returned: always
          sample: PayByBandwidth
          type: str

           internet_max_bandwidth_in  Maximum incoming bandwidth from
                                      the internet network.
          returned: always
          sample: 200
          type: int

           internet_max_bandwidth_out  Maximum incoming bandwidth from
                                       the internet network.
          returned: always
          sample: 20
          type: int

           io_optimized  Indicates whether the instance is optimized
                         for EBS I/O.
          returned: always
          sample: false
          type: bool

           memory  Memory size of the instance.
          returned: always
          sample: 8192
          type: int

           network_interfaces  One or more network interfaces for the
                               instance.
          returned: always
          type: complex
          contains:

             mac_address  The MAC address.
            returned: always
            sample: 00:11:22:33:44:55
            type: str

             network_interface_id  The ID of the network interface.
            returned: always
            sample: eni-01234567
            type: str

             primary_ip_address  The primary IPv4 address of the
                                 network interface within the vswitch.
            returned: always
            sample: 10.0.0.1
            type: str

           osname  The operation system name of the instance owned.
          returned: always
          sample: CentOS
          type: str

           ostype  The operation system type of the instance owned.
          returned: always
          sample: linux
          type: str

           private_ip_address  The IPv4 address of the network
                               interface within the subnet.
          returned: always
          sample: 10.0.0.1
          type: str

           public_ip_address  The public IPv4 address assigned to the
                              instance or eip address.
          returned: always
          sample: 43.0.0.1
          type: str

           resource_group_id  The ID of the resource group to which
                              the instance belongs.
          returned: always
          sample: my-ecs-group
          type: str

           security_groups  One or more security groups for the
                            instance.
          elements: dict
          returned: always
          type: list
          contains:

             group_id  The ID of the security group.
            returned: always
            sample: sg-0123456
            type: str

             group_name  The name of the security group.
            returned: always
            sample: my-security-group
            type: str

           spot_price_limit  The maximum hourly price for the
                             preemptible instance.
          returned: always
          sample: 0.97
          type: float

           spot_strategy  The bidding mode of the pay-as-you-go
                          instance.
          returned: always
          sample: NoSpot
          type: str

           status  The current status of the instance.
          returned: always
          sample: running
          type: str

           tags  Any tags assigned to the instance.
          returned: always
          sample: null
          type: dict

           user_data  User-defined data.
          returned: always
          sample: null
          type: dict

           vpc_id  The ID of the VPC the instance is in.
          returned: always
          sample: vpc-0011223344
          type: str

           vswitch_id  The ID of the vswitch in which the instance is
                       running.
          returned: always
          sample: vsw-dew00abcdef
          type: str

