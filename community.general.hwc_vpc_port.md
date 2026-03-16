> MODULE [1mcommunity.general.hwc_vpc_port[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_port.py)

  VPC port management.

[1mOPTIONS[0m (red indicates it is required):

   admin_state_up  Specifies the administrative state of the port.
        default: null
        type: bool

   allowed_address_pairs  Specifies a set of zero or more allowed
                          address pairs.
        default: null
        elements: dict
        type: list
        suboptions:

           ip_address  Specifies the IP address. It cannot set it to
                       0.0.0.0. Configure an independent security
                       group for the port if a large CIDR block
                       (subnet mask less than 24) is configured for
                       parameter allowed_address_pairs.
          default: null
          type: str

           mac_address  Specifies the MAC address.
          default: null
          type: str

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   extra_dhcp_opts  Specifies the extended option of DHCP.
        default: null
        elements: dict
        type: list
        suboptions:

           name  Specifies the option name.
          default: null
          type: str

           value  Specifies the option value.
          default: null
          type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   ip_address  Specifies the port IP address.
        default: null
        type: str

   name    Specifies the port name. The value can contain no more than
           255 characters.
        default: null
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

   security_groups  Specifies the ID of the security group.
        default: null
        elements: str
        type: list

   state   Whether the given object should exist in Huawei Cloud.
        choices: [present, absent]
        default: present
        type: str

   [1msubnet_id[0m  Specifies the ID of the subnet to which the port
              belongs.
        type: str

   timeouts  The timeouts for each operations.
        default: {}
        type: dict
        suboptions:

           create  The timeouts for create operation.
          default: 15m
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
# create a port
- name: Create vpc
  hwc_network_vpc:
    cidr: "192.168.100.0/24"
    name: "ansible_network_vpc_test"
  register: vpc
- name: Create subnet
  hwc_vpc_subnet:
    gateway_ip: "192.168.100.32"
    name: "ansible_network_subnet_test"
    dhcp_enable: true
    vpc_id: "{{ vpc.id }}"
    cidr: "192.168.100.0/26"
  register: subnet
- name: Create a port
  community.general.hwc_vpc_port:
    subnet_id: "{{ subnet.id }}"
    ip_address: "192.168.100.33"

[1mRETURN VALUES:[0m

   admin_state_up  Specifies the administrative state of the port.
        returned: success
        type: bool

   allowed_address_pairs  Specifies a set of zero or more allowed
                          address pairs.
        returned: success
        type: list
        contains:

           ip_address  Specifies the IP address. It cannot set it to
                       0.0.0.0. Configure an independent security
                       group for the port if a large CIDR block
                       (subnet mask less than 24) is configured for
                       parameter allowed_address_pairs.
          returned: success
          type: str

           mac_address  Specifies the MAC address.
          returned: success
          type: str

   extra_dhcp_opts  Specifies the extended option of DHCP.
        returned: success
        type: list
        contains:

           name  Specifies the option name.
          returned: success
          type: str

           value  Specifies the option value.
          returned: success
          type: str

   ip_address  Specifies the port IP address.
        returned: success
        type: str

   mac_address  Specifies the port MAC address.
        returned: success
        type: str

   name    Specifies the port name. The value can contain no more than
           255 characters.
        returned: success
        type: str

   security_groups  Specifies the ID of the security group.
        returned: success
        type: list

   subnet_id  Specifies the ID of the subnet to which the port
              belongs.
        returned: success
        type: str

