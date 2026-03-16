> MODULE [1mcommunity.general.hwc_vpc_peering_connect[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_peering_connect.py)

  VPC peering management.

[1mOPTIONS[0m (red indicates it is required):

   description  The description of vpc peering connection.
        default: null
        type: str

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   [1mlocal_vpc_id[0m  Specifies the ID of local VPC.
        type: str

   [1mname[0m    Specifies the name of the VPC peering connection. The value
           can contain 1 to 64 characters.
        type: str

   [1mpassword[0m  The password to login with.
        type: str

   [1mpeering_vpc[0m  Specifies information about the peering VPC.
        type: dict
        suboptions:

           project_id  Specifies the ID of the project which the
                       peering vpc belongs to.
          default: null
          type: str

           [1mvpc_id[0m  Specifies the ID of peering VPC.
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
# create a peering connect
- name: Create a local vpc
  hwc_network_vpc:
    cidr: "192.168.0.0/16"
    name: "ansible_network_vpc_test_local"
  register: vpc1
- name: Create a peering vpc
  hwc_network_vpc:
    cidr: "192.168.0.0/16"
    name: "ansible_network_vpc_test_peering"
  register: vpc2
- name: Create a peering connect
  community.general.hwc_vpc_peering_connect:
    local_vpc_id: "{{ vpc1.id }}"
    name: "ansible_network_peering_test"
    peering_vpc:
      vpc_id: "{{ vpc2.id }}"

[1mRETURN VALUES:[0m

   description  The description of vpc peering connection.
        returned: success
        type: str

   local_vpc_id  Specifies the ID of local VPC.
        returned: success
        type: str

   name    Specifies the name of the VPC peering connection. The value
           can contain 1 to 64 characters.
        returned: success
        type: str

   peering_vpc  Specifies information about the peering VPC.
        returned: success
        type: dict
        contains:

           project_id  Specifies the ID of the project which the
                       peering vpc belongs to.
          returned: success
          type: str

           vpc_id  Specifies the ID of peering VPC.
          returned: success
          type: str

