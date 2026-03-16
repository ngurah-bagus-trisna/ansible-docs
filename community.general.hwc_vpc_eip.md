> MODULE [1mcommunity.general.hwc_vpc_eip[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_vpc_eip.py)

  Elastic IP management.

[1mOPTIONS[0m (red indicates it is required):

   dedicated_bandwidth  Specifies the dedicated bandwidth object.
        default: null
        type: dict
        suboptions:

           [1mcharge_mode[0m  Specifies whether the bandwidth is billed by
                        traffic or by bandwidth size. The value can be
                        bandwidth or traffic. If this parameter is
                        left blank or is null character string,
                        default value bandwidth is used. For IPv6
                        addresses, the default parameter value is
                        bandwidth outside China and is traffic in
                        China.
          type: str

           [1mname[0m  Specifies the bandwidth name. The value is a string
                 of 1 to 64 characters that can contain letters,
                 digits, underscores (`_'), hyphens (`-'), and periods
                 (`.').
          type: str

           [1msize[0m  Specifies the bandwidth size. The value ranges from 1
                 Mbit/s to 2000 Mbit/s by default. (The specific range
                 may vary depending on the configuration in each
                 region. You can see the bandwidth range of each
                 region on the management console.) The minimum unit
                 for bandwidth adjustment varies depending on the
                 bandwidth range. The details are as follows.
                 The minimum unit is 1 Mbit/s if the allowed bandwidth
                 size ranges from 0 to 300 Mbit/s (with 300 Mbit/s
                 included).
                 The minimum unit is 50 Mbit/s if the allowed
                 bandwidth size ranges 300 Mbit/s to 1000 Mbit/s (with
                 1000 Mbit/s included).
                 The minimum unit is 500 Mbit/s if the allowed
                 bandwidth size is greater than 1000 Mbit/s.
          type: int

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   enterprise_project_id  Specifies the enterprise project ID.
        default: null
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   ip_version  The value can be 4 (IPv4 address) or 6 (IPv6 address).
               If this parameter is left blank, an IPv4 address will
               be assigned.
        default: null
        type: int

   ipv4_address  Specifies the obtained IPv4 EIP. The system
                 automatically assigns an EIP if you do not specify
                 it.
        default: null
        type: str

   [1mpassword[0m  The password to login with.
        type: str

   port_id  Specifies the port ID. This parameter is returned only
            when a private IP address is bound with the EIP.
        default: null
        type: str

   [1mproject[0m  The name of the Tenant (Identity v2) or Project (Identity
            v3).
            Currently only project names are supported, and not
            project IDs.
        type: str

   region  The region to which the project belongs.
        default: null
        type: str

   shared_bandwidth_id  Specifies the ID of shared bandwidth.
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
          default: 5m
          type: str

           update  The timeouts for update operation.
          default: 5m
          type: str

   [1mtype[0m    Specifies the EIP type.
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
# create an eip and bind it to a port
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
  hwc_vpc_port:
    subnet_id: "{{ subnet.id }}"
    ip_address: "192.168.100.33"
  register: port
- name: Create an eip and bind it to a port
  community.general.hwc_vpc_eip:
    type: "5_bgp"
    dedicated_bandwidth:
      charge_mode: "traffic"
      name: "ansible_test_dedicated_bandwidth"
      size: 1
    port_id: "{{ port.id }}"

[1mRETURN VALUES:[0m

   create_time  Specifies the time (UTC time) when the EIP was
                assigned.
        returned: success
        type: str

   dedicated_bandwidth  Specifies the dedicated bandwidth object.
        returned: success
        type: dict
        contains:

           charge_mode  Specifies whether the bandwidth is billed by
                        traffic or by bandwidth size. The value can be
                        bandwidth or traffic. If this parameter is
                        left blank or is null character string,
                        default value bandwidth is used. For IPv6
                        addresses, the default parameter value is
                        bandwidth outside China and is traffic in
                        China.
          returned: success
          type: str

           id  Specifies the ID of dedicated bandwidth.
          returned: success
          type: str

           name  Specifies the bandwidth name. The value is a string
                 of 1 to 64 characters that can contain letters,
                 digits, underscores (`_'), hyphens (`-'), and periods
                 (`.').
          returned: success
          type: str

           size  Specifies the bandwidth size. The value ranges from 1
                 Mbit/s to 2000 Mbit/s by default. (The specific range
                 may vary depending on the configuration in each
                 region. You can see the bandwidth range of each
                 region on the management console.) The minimum unit
                 for bandwidth adjustment varies depending on the
                 bandwidth range. The details are as follows:.
                 The minimum unit is 1 Mbit/s if the allowed bandwidth
                 size ranges from 0 to 300 Mbit/s (with 300 Mbit/s
                 included).
                 The minimum unit is 50 Mbit/s if the allowed
                 bandwidth size ranges 300 Mbit/s to 1000 Mbit/s (with
                 1000 Mbit/s included).
                 The minimum unit is 500 Mbit/s if the allowed
                 bandwidth size is greater than 1000 Mbit/s.
          returned: success
          type: int

   enterprise_project_id  Specifies the enterprise project ID.
        returned: success
        type: str

   ip_version  The value can be 4 (IPv4 address) or 6 (IPv6 address).
               If this parameter is left blank, an IPv4 address will
               be assigned.
        returned: success
        type: int

   ipv4_address  Specifies the obtained IPv4 EIP. The system
                 automatically assigns an EIP if you do not specify
                 it.
        returned: success
        type: str

   ipv6_address  Specifies the obtained IPv6 EIP.
        returned: success
        type: str

   port_id  Specifies the port ID. This parameter is returned only
            when a private IP address is bound with the EIP.
        returned: success
        type: str

   private_ip_address  Specifies the private IP address bound with the
                       EIP. This parameter is returned only when a
                       private IP address is bound with the EIP.
        returned: success
        type: str

   shared_bandwidth_id  Specifies the ID of shared bandwidth.
        returned: success
        type: str

   type    Specifies the EIP type.
        returned: success
        type: str

