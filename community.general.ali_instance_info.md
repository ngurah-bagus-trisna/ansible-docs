> MODULE [1mcommunity.general.ali_instance_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ali_instance_info.py)

  This module fetches data from the Open API in Alicloud. The module
  must be called from within the ECS instance itself.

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

   filters  A dict of filters to apply. Each dict item consists of a
            filter key and a filter value. The filter keys can be all
            of request parameters. See
            https://www.alibabacloud.com/help/doc-detail/25506.htm for
            parameter details. Filter keys can be same as request
            parameter name or be lower case and use underscore (`"_"')
            or dash (`"-"') to connect different words in one
            parameter. `InstanceIds' should be a list. `Tag.n.Key' and
            `Tag.n.Value' should be a dict and using `tags' instead.
        default: null
        type: dict

   name_prefix  Use a instance name prefix to filter ECS instances.
        default: null
        type: str

   profile  This is the Alicloud profile name as set in the shared
            credentials file. It can also be sourced from the
            `ALICLOUD_PROFILE' environment variable.
        default: null
        type: str

   shared_credentials_file  This is the path to the shared credentials
                            file. It can also be sourced from the
                            `ALICLOUD_SHARED_CREDENTIALS_FILE'
                            environment variable.
                            If this is not set and a profile is
                            specified, `~/.aliyun/config.json' will be
                            used.
        default: null
        type: str

   tags    A hash/dictionaries of instance tags. `{"key":"value"}'.
        aliases: [instance_tags]
        default: null
        type: dict

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full
        version_added: 3.3.0
        version_added_collection: community.general

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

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

[1mREQUIREMENTS:[0m  Python >= 3.6, footmark >= 1.13.0


[1mAUTHOR[0m: He Guimin (@xiaozhu36)

[1mEXAMPLES:[0m
# Fetch instances details according to setting different filters

- name: Find all instances in the specified region
  community.general.ali_instance_info:
  register: all_instances

- name: Find all instances based on the specified ids
  community.general.ali_instance_info:
    instance_ids:
      - "i-35b333d9"
      - "i-ddav43kd"
  register: instances_by_ids

- name: Find all instances based on the specified name_prefix
  community.general.ali_instance_info:
    name_prefix: "ecs_instance_"
  register: instances_by_name_prefix

- name: Find instances based on tags
  community.general.ali_instance_info:
    tags:
      Test: "add"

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

             device_name  The device name exposed to the instance (for
                          example, /dev/xvda).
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
                              instance or EIP address.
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

           status  The current status of the instance.
          returned: always
          sample: running
          type: str

           tags  Any tags assigned to the instance.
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

