> MODULE [1mcommunity.general.hwc_vpc_security_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_security_group.py)

  VPC security group management.

[1mOPTIONS[0m (red indicates it is required):

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   enterprise_project_id  Specifies the enterprise project ID. When
                          creating a security group, associate the
                          enterprise project ID with the security
                          group.s.
        default: null
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   [1mname[0m    Specifies the security group name. The value is a string of
           1 to 64 characters that can contain letters, digits,
           underscores (`_'), hyphens (`-'), and periods (`.').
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

   state   Whether the given object should exist in Huawei Cloud.
        choices: [present, absent]
        default: present
        type: str

   [1muser[0m    The user name to login with.
           Currently only user names are supported, and not user IDs.
        type: str

   vpc_id  Specifies the resource ID of the VPC to which the security
           group belongs.
        default: null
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
      * If `id' option is provided, it takes precedence over
        `name', `enterprise_project_id', and `vpc_id' for
        security group selection.
      * `name', `enterprise_project_id' and `vpc_id' are used
        for security group selection. If more than one security
        group with this options exists, execution is aborted.
      * No parameter support updating. If one of option is
        changed, the module will create a new resource.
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
# create a security group
- name: Create a security group
  community.general.hwc_vpc_security_group:
    name: "ansible_network_security_group_test"

[1mRETURN VALUES:[0m

   enterprise_project_id  Specifies the enterprise project ID. When
                          creating a security group, associate the
                          enterprise project ID with the security
                          group.
        returned: success
        type: str

   name    Specifies the security group name. The value is a string of
           1 to 64 characters that can contain letters, digits,
           underscores (`_'), hyphens (`-'), and periods (`.').
        returned: success
        type: str

   rules   Specifies the security group rule, which ensures that
           resources in the security group can communicate with one
           another.
        returned: success
        type: complex
        contains:

           description  Provides supplementary information about the
                        security group rule.
          returned: success
          type: str

           direction  Specifies the direction of access control. The
                      value can be egress or ingress.
          returned: success
          type: str

           ethertype  Specifies the IP protocol version. The value can
                      be IPv4 or IPv6.
          returned: success
          type: str

           id  Specifies the security group rule ID.
          returned: success
          type: str

           port_range_max  Specifies the end port number. The value
                           ranges from 1 to 65535. If the protocol is
                           not icmp, the value cannot be smaller than
                           the port_range_min value. An empty value
                           indicates all ports.
          returned: success
          type: int

           port_range_min  Specifies the start port number. The value
                           ranges from 1 to 65535. The value cannot be
                           greater than the port_range_max value. An
                           empty value indicates all ports.
          returned: success
          type: int

           protocol  Specifies the protocol type. The value can be
                     icmp, tcp, udp, or others. If the parameter is
                     left blank, the security group supports all
                     protocols.
          returned: success
          type: str

           remote_address_group_id  Specifies the ID of remote IP
                                    address group.
          returned: success
          type: str

           remote_group_id  Specifies the ID of the peer security
                            group.
          returned: success
          type: str

           remote_ip_prefix  Specifies the remote IP address. If the
                             access control direction is set to
                             egress, the parameter specifies the
                             source IP address. If the access control
                             direction is set to ingress, the
                             parameter specifies the destination IP
                             address.
          returned: success
          type: str

   vpc_id  Specifies the resource ID of the VPC to which the security
           group belongs.
        returned: success
        type: str

