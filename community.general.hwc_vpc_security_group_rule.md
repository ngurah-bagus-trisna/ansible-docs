> MODULE [1mcommunity.general.hwc_vpc_security_group_rule[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_security_group_rule.py)

  VPC security group management.

[1mOPTIONS[0m (red indicates it is required):

   description  Provides supplementary information about the security
                group rule. The value is a string of no more than 255
                characters that can contain letters and digits.
        default: null
        type: str

   [1mdirection[0m  Specifies the direction of access control. The value can
              be egress or ingress.
        type: str

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   ethertype  Specifies the IP protocol version. The value can be IPv4
              or IPv6. If you do not set this parameter, IPv4 is used
              by default.
        default: null
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   [1mpassword[0m  The password to login with.
        type: str

   port_range_max  Specifies the end port number. The value ranges
                   from 1 to 65535. If the protocol is not icmp, the
                   value cannot be smaller than the port_range_min
                   value. An empty value indicates all ports.
        default: null
        type: int

   port_range_min  Specifies the start port number. The value ranges
                   from 1 to 65535. The value cannot be greater than
                   the port_range_max value. An empty value indicates
                   all ports.
        default: null
        type: int

   [1mproject[0m  The name of the Tenant (Identity v2) or Project (Identity
            v3).
            Currently only project names are supported, and not
            project IDs.
        type: str

   protocol  Specifies the protocol type. The value can be icmp, tcp,
             or udp. If the parameter is left blank, the security
             group supports all protocols.
        default: null
        type: str

   region  The region to which the project belongs.
        default: null
        type: str

   remote_group_id  Specifies the ID of the peer security group. The
                    value is exclusive with parameter
                    remote_ip_prefix.
        default: null
        type: str

   remote_ip_prefix  Specifies the remote IP address. If the access
                     control direction is set to egress, the parameter
                     specifies the source IP address. If the access
                     control direction is set to ingress, the
                     parameter specifies the destination IP address.
                     The value can be in the CIDR format or IP
                     addresses. The parameter is exclusive with
                     parameter remote_group_id.
        default: null
        type: str

   [1msecurity_group_id[0m  Specifies the security group rule ID, which
                      uniquely identifies the security group rule.
        type: str

   state   Whether the given object should exist in Huawei Cloud.
        choices: [present, absent]
        default: present
        type: str

   [1muser[0m    The user name to login with.
           Currently only user names are supported, and not user IDs.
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
        `security_group_id' for security group rule selection.
      * `security_group_id' is used for security group rule
        selection. If more than one security group rule with
        this options exists, execution is aborted.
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
# create a security group rule
- name: Create a security group
  hwc_vpc_security_group:
    name: "ansible_network_security_group_test"
  register: sg
- name: Create a security group rule
  community.general.hwc_vpc_security_group_rule:
    direction: "ingress"
    protocol: "tcp"
    ethertype: "IPv4"
    port_range_max: 22
    security_group_id: "{{ sg.id }}"
    port_range_min: 22
    remote_ip_prefix: "0.0.0.0/0"

[1mRETURN VALUES:[0m

   description  Provides supplementary information about the security
                group rule. The value is a string of no more than 255
                characters that can contain letters and digits.
        returned: success
        type: str

   direction  Specifies the direction of access control. The value can
              be egress or ingress.
        returned: success
        type: str

   ethertype  Specifies the IP protocol version. The value can be IPv4
              or IPv6. If you do not set this parameter, IPv4 is used
              by default.
        returned: success
        type: str

   port_range_max  Specifies the end port number. The value ranges
                   from 1 to 65535. If the protocol is not icmp, the
                   value cannot be smaller than the port_range_min
                   value. An empty value indicates all ports.
        returned: success
        type: int

   port_range_min  Specifies the start port number. The value ranges
                   from 1 to 65535. The value cannot be greater than
                   the port_range_max value. An empty value indicates
                   all ports.
        returned: success
        type: int

   protocol  Specifies the protocol type. The value can be icmp, tcp,
             or udp. If the parameter is left blank, the security
             group supports all protocols.
        returned: success
        type: str

   remote_group_id  Specifies the ID of the peer security group. The
                    value is exclusive with parameter
                    remote_ip_prefix.
        returned: success
        type: str

   remote_ip_prefix  Specifies the remote IP address. If the access
                     control direction is set to egress, the parameter
                     specifies the source IP address. If the access
                     control direction is set to ingress, the
                     parameter specifies the destination IP address.
                     The value can be in the CIDR format or IP
                     addresses. The parameter is exclusive with
                     parameter remote_group_id.
        returned: success
        type: str

   security_group_id  Specifies the security group rule ID, which
                      uniquely identifies the security group rule.
        returned: success
        type: str

