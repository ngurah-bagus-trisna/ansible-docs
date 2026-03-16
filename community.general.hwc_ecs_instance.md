> MODULE [1mcommunity.general.hwc_ecs_instance[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_ecs_instance.py)

  Instance management.

[1mOPTIONS[0m (red indicates it is required):

   admin_pass  Specifies the initial login password of the
               administrator account for logging in to an ECS using
               password authentication. The Linux administrator is
               root, and the Windows administrator is Administrator.
               Password complexity requirements, consists of 8 to 26
               characters. The password must contain at least three of
               the following character types 'uppercase letters,
               lowercase letters, digits, and special characters
               (`!@$%^-_=+[{}]:,./?')'. The password cannot contain
               the username or the username in reverse. The Windows
               ECS password cannot contain the username, the username
               in reverse, or more than two consecutive characters in
               the username.
        default: null
        type: str

   [1mavailability_zone[0m  Specifies the name of the AZ where the ECS is
                      located.
        type: str

   data_volumes  Specifies the data disks of ECS instance.
        default: null
        elements: dict
        type: list
        suboptions:

           device  Specifies the disk device name.
          default: null
          type: str

           [1mvolume_id[0m  Specifies the disk ID.
          type: str

   description  Specifies the description of an ECS, which is a null
                string by default. Can contain a maximum of 85
                characters. Cannot contain special characters, such as
                `<' and `>'.
        default: null
        type: str

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   eip_id  Specifies the ID of the elastic IP address assigned to the
           ECS. Only elastic IP addresses in the DOWN state can be
           assigned.
        default: null
        type: str

   enable_auto_recovery  Specifies whether automatic recovery is
                         enabled on the ECS.
        default: null
        type: bool

   enterprise_project_id  Specifies the ID of the enterprise project
                          to which the ECS belongs.
        default: null
        type: str

   [1mflavor_name[0m  Specifies the name of the system flavor.
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   [1mimage_id[0m  Specifies the ID of the system image.
        type: str

   [1mname[0m    Specifies the ECS name. Value requirements consists of 1 to
           64 characters, including letters, digits, underscores
           (`_'), hyphens (`-'), periods (`.').
        type: str

   [1mnics[0m    Specifies the NIC information of the ECS. Constraints the
           network of the NIC must belong to the VPC specified by
           vpc_id. A maximum of 12 NICs can be attached to an ECS.
        elements: dict
        type: list
        suboptions:

           [1mip_address[0m  Specifies the IP address of the NIC. The value
                       is an IPv4 address. Its value must be an unused
                       IP address in the network segment of the
                       subnet.
          type: str

           [1msubnet_id[0m  Specifies the ID of subnet.
          type: str

   [1mpassword[0m  The password to login with.
        type: str

   [1mproject[0m  The name of the Tenant (Identity v2) or Project (Identity
            v3).
            Currently only project names are supported, and not
            project IDs.
        type: str

   region  The region to which the project belongs.
        default: null
        type: str

   [1mroot_volume[0m  Specifies the configuration of the ECS's system disks.
        type: dict
        suboptions:

           size  Specifies the system disk size, in GB. The value
                 range is 1 to 1024. The system disk size must be
                 greater than or equal to the minimum system disk size
                 supported by the image (min_disk attribute of the
                 image). If this parameter is not specified or is set
                 to 0, the default system disk size is the minimum
                 value of the system disk in the image (min_disk
                 attribute of the image).
          default: null
          type: int

           snapshot_id  Specifies the snapshot ID or ID of the
                        original data disk contained in the full-ECS
                        image.
          default: null
          type: str

           [1mvolume_type[0m  Specifies the ECS system disk type.
                        SATA is common I/O disk type.
                        SAS is high I/O disk type.
                        SSD is ultra-high I/O disk type.
                        Co-p1 is high I/O (performance-optimized I)
                        disk type.
                        Uh-l1 is ultra-high I/O (latency-optimized)
                        disk type.
                        NOTE is For HANA, HL1, and HL2 ECSs, use co-p1
                        and uh-l1 disks. For other ECSs, do not use
                        co-p1 or uh-l1 disks.
          type: str

   security_groups  Specifies the security groups of the ECS. If this
                    parameter is left blank, the default security
                    group is bound to the ECS by default.
        default: null
        elements: str
        type: list

   server_metadata  Specifies the metadata of ECS to be created.
        default: null
        type: dict

   server_tags  Specifies the tags of an ECS. When you create ECSs,
                one ECS supports up to 10 tags.
        default: null
        type: dict

   ssh_key_name  Specifies the name of the SSH key used for logging in
                 to the ECS.
        default: null
        type: str

   state   Whether the given object should exist in Huawei Cloud.
        choices: [present, absent]
        default: present
        type: str

   timeouts  The timeouts for each operations.
        default: {}
        type: dict
        suboptions:

           create  The timeouts for create operation.
          default: 30m
          type: str

           delete  The timeouts for delete operation.
          default: 30m
          type: str

           update  The timeouts for update operation.
          default: 30m
          type: str

   [1muser[0m    The user name to login with.
           Currently only user names are supported, and not user IDs.
        type: str

   user_data  Specifies the user data to be injected during the ECS
              creation process. Text, text files, and gzip files can
              be injected. The content to be injected must be encoded
              with base64. The maximum size of the content to be
              injected (before encoding) is 32 KB. For Linux ECSs,
              this parameter does not take effect when adminPass is
              used.
        default: null
        type: str

   [1mvpc_id[0m  Specifies the ID of the VPC to which the ECS belongs.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * For authentication, you can set identity_endpoint using
        the `ANSIBLE_HWC_IDENTITY_ENDPOINT' environment
        variable.
      * For authentication, you can set user using the
        `ANSIBLE_HWC_USER' environment variable.
      * For authentication, you can set password using the
        `ANSIBLE_HWC_PASSWORD' environment variable.
      * For authentication, you can set domain using the
        `ANSIBLE_HWC_DOMAIN' environment variable.
      * For authentication, you can set project using the
        `ANSIBLE_HWC_PROJECT' environment variable.
      * For authentication, you can set region using the
        `ANSIBLE_HWC_REGION' environment variable.
      * Environment variables values will only be used if the
        playbook values are not set.

[1mREQUIREMENTS:[0m  keystoneauth1 >= 3.6.0


[1mAUTHOR[0m: Huawei Inc. (@huaweicloud)

[1mEXAMPLES:[0m
# create an ecs instance
- name: Create a vpc
  hwc_network_vpc:
    cidr: "192.168.100.0/24"
    name: "ansible_network_vpc_test"
  register: vpc
- name: Create a subnet
  hwc_vpc_subnet:
    gateway_ip: "192.168.100.32"
    name: "ansible_network_subnet_test"
    dhcp_enable: true
    vpc_id: "{{ vpc.id }}"
    cidr: "192.168.100.0/26"
  register: subnet
- name: Create a eip
  hwc_vpc_eip:
    dedicated_bandwidth:
      charge_mode: "traffic"
      name: "ansible_test_dedicated_bandwidth"
      size: 1
    type: "5_bgp"
  register: eip
- name: Create a disk
  hwc_evs_disk:
    availability_zone: "cn-north-1a"
    name: "ansible_evs_disk_test"
    volume_type: "SATA"
    size: 10
  register: disk
- name: Create an instance
  community.general.hwc_ecs_instance:
    data_volumes:
      - volume_id: "{{ disk.id }}"
    enable_auto_recovery: false
    eip_id: "{{ eip.id }}"
    name: "ansible_ecs_instance_test"
    availability_zone: "cn-north-1a"
    nics:
      - subnet_id: "{{ subnet.id }}"
        ip_address: "192.168.100.33"
      - subnet_id: "{{ subnet.id }}"
        ip_address: "192.168.100.34"
    server_tags:
      my_server: "my_server"
    image_id: "8da46d6d-6079-4e31-ad6d-a7167efff892"
    flavor_name: "s3.small.1"
    vpc_id: "{{ vpc.id }}"
    root_volume:
      volume_type: "SAS"

[1mRETURN VALUES:[0m

   admin_pass  Specifies the initial login password of the
               administrator account for logging in to an ECS using
               password authentication. The Linux administrator is
               root, and the Windows administrator is Administrator.
               Password complexity requirements consists of 8 to 26
               characters. The password must contain at least three of
               the following character types "uppercase letters,
               lowercase letters, digits, and special characters
               (!@$%^-_=+[{}]:,./?)". The password cannot contain the
               username or the username in reverse. The Windows ECS
               password cannot contain the username, the username in
               reverse, or more than two consecutive characters in the
               username.
        returned: success
        type: str

   availability_zone  Specifies the name of the AZ where the ECS is
                      located.
        returned: success
        type: str

   config_drive  Specifies the configuration driver.
        returned: success
        type: str

   created  Specifies the time when an ECS was created.
        returned: success
        type: str

   data_volumes  Specifies the data disks of ECS instance.
        returned: success
        type: list
        contains:

           device  Specifies the disk device name.
          returned: success
          type: str

           volume_id  Specifies the disk ID.
          returned: success
          type: str

   description  Specifies the description of an ECS, which is a null
                string by default. Can contain a maximum of 85
                characters. Cannot contain special characters, such as
                < and >.
        returned: success
        type: str

   disk_config_type  Specifies the disk configuration type. MANUAL is
                     The image space is not expanded. AUTO is the
                     image space of the system disk will be expanded
                     to be as same as the flavor.
        returned: success
        type: str

   eip_id  Specifies the ID of the elastic IP address assigned to the
           ECS. Only elastic IP addresses in the DOWN state can be
           assigned.
        returned: success
        type: str

   enable_auto_recovery  Specifies whether automatic recovery is
                         enabled on the ECS.
        returned: success
        type: bool

   enterprise_project_id  Specifies the ID of the enterprise project
                          to which the ECS belongs.
        returned: success
        type: str

   flavor_name  Specifies the name of the system flavor.
        returned: success
        type: str

   host_name  Specifies the host name of the ECS.
        returned: success
        type: str

   image_id  Specifies the ID of the system image.
        returned: success
        type: str

   image_name  Specifies the image name of the ECS.
        returned: success
        type: str

   name    Specifies the ECS name. Value requirements "Consists of 1
           to 64 characters, including letters, digits, underscores
           (`_'), hyphens (`-'), periods (`.').".
        returned: success
        type: str

   nics    Specifies the NIC information of the ECS. The network of
           the NIC must belong to the VPC specified by vpc_id. A
           maximum of 12 NICs can be attached to an ECS.
        returned: success
        type: list
        contains:

           ip_address  Specifies the IP address of the NIC. The value
                       is an IPv4 address. Its value must be an unused
                       IP address in the network segment of the
                       subnet.
          returned: success
          type: str

           port_id  Specifies the port ID corresponding to the IP
                    address.
          returned: success
          type: str

           subnet_id  Specifies the ID of subnet.
          returned: success
          type: str

   power_state  Specifies the power status of the ECS.
        returned: success
        type: int

   root_volume  Specifies the configuration of the ECS's system disks.
        returned: success
        type: dict
        contains:

           device  Specifies the disk device name.
          returned: success
          type: str

           size  Specifies the system disk size, in GB. The value
                 range is 1 to 1024. The system disk size must be
                 greater than or equal to the minimum system disk size
                 supported by the image (min_disk attribute of the
                 image). If this parameter is not specified or is set
                 to 0, the default system disk size is the minimum
                 value of the system disk in the image (min_disk
                 attribute of the image).
          returned: success
          type: int

           snapshot_id  Specifies the snapshot ID or ID of the
                        original data disk contained in the full-ECS
                        image.
          returned: success
          type: str

           volume_id  Specifies the disk ID.
          returned: success
          type: str

           volume_type  Specifies the ECS system disk type.
                        SATA is common I/O disk type.
                        SAS is high I/O disk type.
                        SSD is ultra-high I/O disk type.
                        Co-p1 is high I/O (performance-optimized I)
                        disk type.
                        Uh-l1 is ultra-high I/O (latency-optimized)
                        disk type.
                        NOTE is For HANA, HL1, and HL2 ECSs, use co-p1
                        and uh-l1 disks. For other ECSs, do not use
                        co-p1 or uh-l1 disks.
          returned: success
          type: str

   security_groups  Specifies the security groups of the ECS. If this
                    parameter is left blank, the default security
                    group is bound to the ECS by default.
        returned: success
        type: list

   server_alias  Specifies the ECS alias.
        returned: success
        type: str

   server_metadata  Specifies the metadata of ECS to be created.
        returned: success
        type: dict

   server_tags  Specifies the tags of an ECS. When you create ECSs,
                one ECS supports up to 10 tags.
        returned: success
        type: dict

   ssh_key_name  Specifies the name of the SSH key used for logging in
                 to the ECS.
        returned: success
        type: str

   status  Specifies the ECS status. Options are ACTIVE, REBOOT,
           HARD_REBOOT, REBUILD, MIGRATING, BUILD, SHUTOFF, RESIZE,
           VERIFY_RESIZE, ERROR, and DELETED.
        returned: success
        type: str

   user_data  Specifies the user data to be injected during the ECS
              creation process. Text, text files, and gzip files can
              be injected. The content to be injected must be encoded
              with base64. The maximum size of the content to be
              injected (before encoding) is 32 KB. For Linux ECSs,
              this parameter does not take effect when adminPass is
              used.
        returned: success
        type: str

   vpc_id  Specifies the ID of the VPC to which the ECS belongs.
        returned: success
        type: str

