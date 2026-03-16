> MODULE [1mcommunity.general.hwc_vpc_private_ip[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_private_ip.py)

  VPC private IP management.

[1mOPTIONS[0m (red indicates it is required):

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   ip_address  Specifies the target IP address. The value can be an
               available IP address in the subnet. If it is not
               specified, the system automatically assigns an IP
               address. Cannot be changed after creating the private
               IP.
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

   state   Whether the given object should exist in Huawei Cloud.
        choices: [present, absent]
        default: present
        type: str

   [1msubnet_id[0m  Specifies the ID of the subnet from which IP addresses
              are assigned. Cannot be changed after creating the
              private IP.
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
        `subnet_id', `ip_address' for private IP selection.
      * `subnet_id', `ip_address' are used for private IP
        selection. If more than one private IP with this options
        exists, execution is aborted.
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
# create a private IP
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
- name: Create a private IP
  community.general.hwc_vpc_private_ip:
    subnet_id: "{{ subnet.id }}"
    ip_address: "192.168.100.33"

[1mRETURN VALUES:[0m

   ip_address  Specifies the target IP address. The value can be an
               available IP address in the subnet. If it is not
               specified, the system automatically assigns an IP
               address.
        returned: success
        type: str

   subnet_id  Specifies the ID of the subnet from which IP addresses
              are assigned.
        returned: success
        type: str

