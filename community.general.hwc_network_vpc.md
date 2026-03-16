> MODULE [1mcommunity.general.hwc_network_vpc[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_network_vpc.py)

  Represents an vpc resource.

[1mOPTIONS[0m (red indicates it is required):

   [1mcidr[0m    The range of available subnets in the VPC.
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

   [1mname[0m    The name of vpc.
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

   state   Whether the given object should exist in VPC.
        choices: [present, absent]
        default: present
        type: str

   timeouts  The timeouts for each operations.
        default: {}
        type: dict
        suboptions:

           create  The timeout for create operation.
          default: 15m
          type: str

           delete  The timeout for delete operation.
          default: 15m
          type: str

           update  The timeout for update operation.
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

[1mREQUIREMENTS:[0m  requests >= 2.18.4, keystoneauth1 >= 3.6.0


[1mAUTHOR[0m: Huawei Inc. (@huaweicloud)

[1mEXAMPLES:[0m
- name: Create a vpc
  community.general.hwc_network_vpc:
    identity_endpoint: "{{ identity_endpoint }}"
    user: "{{ user }}"
    password: "{{ password }}"
    domain: "{{ domain }}"
    project: "{{ project }}"
    region: "{{ region }}"
    name: "vpc_1"
    cidr: "192.168.100.0/24"
    state: present

[1mRETURN VALUES:[0m

   cidr    The range of available subnets in the VPC.
        returned: success
        type: str

   enable_shared_snat  Show whether the shared SNAT is enabled.
        returned: success
        type: bool

   id      The ID of VPC.
        returned: success
        type: str

   name    The name of VPC.
        returned: success
        type: str

   routes  The route information.
        returned: success
        type: complex
        contains:

           destination  The destination network segment of a route.
          returned: success
          type: str

           next_hop  The next hop of a route. If the route type is
                     peering, it will provide VPC peering connection
                     ID.
          returned: success
          type: str

   status  The status of VPC.
        returned: success
        type: str

