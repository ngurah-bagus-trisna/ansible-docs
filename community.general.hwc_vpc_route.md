> MODULE [1mcommunity.general.hwc_vpc_route[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_route.py)

  VPC route management.

[1mOPTIONS[0m (red indicates it is required):

   [1mdestination[0m  Specifies the destination IP address or CIDR block.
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

   [1mnext_hop[0m  Specifies the next hop. The value is VPC peering
             connection ID.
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

   type    Specifies the type of route.
        default: peering
        type: str

   [1muser[0m    The user name to login with.
           Currently only user names are supported, and not user IDs.
        type: str

   [1mvpc_id[0m  Specifies the VPC ID to which route is added.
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
        `destination', `vpc_id', `type', and `next_hop' for
        route selection.
      * `destination', `vpc_id', `type' and `next_hop' are used
        for route selection. If more than one route with this
        options exists, execution is aborted.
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
  hwc_vpc_peering_connect:
    local_vpc_id: "{{ vpc1.id }}"
    name: "ansible_network_peering_test"
    filters:
      - "name"
    peering_vpc:
      vpc_id: "{{ vpc2.id }}"
  register: connect
- name: Create a route
  community.general.hwc_vpc_route:
    vpc_id: "{{ vpc1.id }}"
    destination: "192.168.0.0/16"
    next_hop: "{{ connect.id }}"

[1mRETURN VALUES:[0m

   destination  Specifies the destination IP address or CIDR block.
        returned: success
        type: str

   id      UUID of the route.
        returned: success
        type: str

   next_hop  Specifies the next hop. The value is VPC peering
             connection ID.
        returned: success
        type: str

   type    Specifies the type of route.
        returned: success
        type: str

   vpc_id  Specifies the VPC ID to which route is added.
        returned: success
        type: str

