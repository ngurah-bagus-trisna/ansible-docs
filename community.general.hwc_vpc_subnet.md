> MODULE [1mcommunity.general.hwc_vpc_subnet[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_subnet.py)

  Subnet management.

[1mOPTIONS[0m (red indicates it is required):

   availability_zone  Specifies the AZ to which the subnet belongs.
                      Cannot be changed after creating the subnet.
        default: null
        type: str

   [1mcidr[0m    Specifies the subnet CIDR block. The value must be within
           the VPC CIDR block and be in CIDR format. The subnet mask
           cannot be greater than 28. Cannot be changed after creating
           the subnet.
        type: str

   dhcp_enable  Specifies whether DHCP is enabled for the subnet. The
                value can be true (enabled) or false(disabled), and
                default value is true. If this parameter is set to
                false, newly created ECSs cannot obtain IP addresses,
                and usernames and passwords cannot be injected using
                Cloud-init.
        default: null
        type: bool

   dns_address  Specifies the DNS server addresses for subnet. The
                address in the head will be used first.
        default: null
        elements: str
        type: list

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   [1mgateway_ip[0m  Specifies the gateway of the subnet. The value must be
               an IP address in the subnet. Cannot be changed after
               creating the subnet.
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   [1mname[0m    Specifies the subnet name. The value is a string of 1 to 64
           characters that can contain letters, digits, underscores
           (`_'), hyphens (`-'), and periods (`.').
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

   timeouts  The timeouts for each operations.
        default: {}
        type: dict
        suboptions:

           create  The timeouts for create operation.
          default: 15m
          type: str

           update  The timeouts for update operation.
          default: 15m
          type: str

   [1muser[0m    The user name to login with.
           Currently only user names are supported, and not user IDs.
        type: str

   [1mvpc_id[0m  Specifies the ID of the VPC to which the subnet belongs.
           Cannot be changed after creating the subnet.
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
# create subnet
- name: Create vpc
  hwc_network_vpc:
    cidr: "192.168.100.0/24"
    name: "ansible_network_vpc_test"
  register: vpc
- name: Create subnet
  community.general.hwc_vpc_subnet:
    vpc_id: "{{ vpc.id }}"
    cidr: "192.168.100.0/26"
    gateway_ip: "192.168.100.32"
    name: "ansible_network_subnet_test"
    dhcp_enable: true

[1mRETURN VALUES:[0m

   availability_zone  Specifies the AZ to which the subnet belongs.
        returned: success
        type: str

   cidr    Specifies the subnet CIDR block. The value must be within
           the VPC CIDR block and be in CIDR format. The subnet mask
           cannot be greater than 28.
        returned: success
        type: str

   dhcp_enable  Specifies whether DHCP is enabled for the subnet. The
                value can be true (enabled) or false(disabled), and
                default value is true. If this parameter is set to
                false, newly created ECSs cannot obtain IP addresses,
                and usernames and passwords cannot be injected using
                Cloud-init.
        returned: success
        type: bool

   dns_address  Specifies the DNS server addresses for subnet. The
                address in the head will be used first.
        returned: success
        type: list

   gateway_ip  Specifies the gateway of the subnet. The value must be
               an IP address in the subnet.
        returned: success
        type: str

   name    Specifies the subnet name. The value is a string of 1 to 64
           characters that can contain letters, digits, underscores
           (`_'), hyphens (`-'), and periods (`.').
        returned: success
        type: str

   vpc_id  Specifies the ID of the VPC to which the subnet belongs.
        returned: success
        type: str

