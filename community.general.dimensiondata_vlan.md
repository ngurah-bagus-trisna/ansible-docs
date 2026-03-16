> MODULE [1mcommunity.general.dimensiondata_vlan[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dimensiondata_vlan.py)

  Manage VLANs in Cloud Control network domains.

[1mOPTIONS[0m (red indicates it is required):

   allow_expand  Permit expansion of the target VLAN's network if the
                 module parameters specify a larger network than the
                 VLAN currently possesses.
                 If `false', the module will fail under these
                 conditions.
                 This is intended to prevent accidental expansion of a
                 VLAN's network (since this operation is not
                 reversible).
        default: false
        type: bool

   description  A description of the VLAN.
        default: ''
        type: str

   [1mlocation[0m  The target datacenter.
        type: str

   mcp_password  The password used to authenticate to the CloudControl
                 API.
                 If not specified, will fall back to `MCP_PASSWORD'
                 from environment variable or `~/.dimensiondata'.
                 Required if `mcp_user' is specified.
        default: null
        type: str

   mcp_user  The username used to authenticate to the CloudControl
             API.
             If not specified, will fall back to `MCP_USER' from
             environment variable or `~/.dimensiondata'.
        default: null
        type: str

   [1mname[0m    The name of the target VLAN.
        type: str

   [1mnetwork_domain[0m  The ID or name of the target network domain.
        type: str

   private_ipv4_base_address  The base address for the VLAN's IPv4
                              network (for example `192.168.1.0').
        default: ''
        type: str

   private_ipv4_prefix_size  The size of the IPv4 address space, for
                             example `24'.
                             Required, if `private_ipv4_base_address'
                             is specified.
        default: 0
        type: int

   region  The target region.
           Regions are defined in Apache libcloud project
           [libcloud/common/dimensiondata.py].
           They are also listed in
           https://libcloud.readthedocs.io/en/latest/compute/drivers/dimensiondata.html.
           Note that the default value `na' stands for "North
           America".
           The module prepends `dd-' to the region choice.
        default: na
        type: str

   state   The desired state for the target VLAN.
           `readonly' ensures that the state is only ever read, not
           modified (the module will fail if the resource does not
           exist).
        choices: [present, absent, readonly]
        default: present
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on private instances of
                   the CloudControl API that use self-signed
                   certificates.
        default: true
        type: bool

   wait    Should we wait for the task to complete before moving onto
           the next.
        default: false
        type: bool

   wait_poll_interval  The amount of time (in seconds) to wait between
                       checks for task completion.
                       Only applicable if `wait=true'.
        default: 2
        type: int

   wait_time  The maximum amount of time (in seconds) to wait for the
              task to complete.
              Only applicable if `wait=true'.
        default: 600
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Adam Friedman (@tintoy)

[1mEXAMPLES:[0m
- name: Add or update VLAN
  community.general.dimensiondata_vlan:
    region: na
    location: NA5
    network_domain: test_network
    name: my_vlan1
    description: A test VLAN
    private_ipv4_base_address: 192.168.23.0
    private_ipv4_prefix_size: 24
    state: present
    wait: true

- name: Read / get VLAN details
  community.general.dimensiondata_vlan:
    region: na
    location: NA5
    network_domain: test_network
    name: my_vlan1
    state: readonly
    wait: true

- name: Delete a VLAN
  community.general.dimensiondata_vlan:
    region: na
    location: NA5
    network_domain: test_network
    name: my_vlan_1
    state: absent
    wait: true

[1mRETURN VALUES:[0m

   vlan    Dictionary describing the VLAN.
        returned: On success when `state=present'
        type: complex
        contains:

           description  VLAN description.
          sample: My VLAN description
          type: str

           id  VLAN ID.
          sample: aaaaa000-a000-4050-a215-2808934ccccc
          type: str

           location  Datacenter location.
          sample: NA3
          type: str

           name  VLAN name.
          sample: My VLAN
          type: str

           private_ipv4_base_address  The base address for the VLAN's
                                      private IPV4 network.
          sample: 192.168.23.0
          type: str

           private_ipv4_gateway_address  The gateway address for the
                                         VLAN's private IPV4 network.
          sample: 192.168.23.1
          type: str

           private_ipv4_prefix_size  The prefix size for the VLAN's
                                     private IPV4 network.
          sample: 24
          type: int

           private_ipv6_base_address  The base address for the VLAN's
                                      IPV6 network.
          sample: 2402:9900:111:1195:0:0:0:0
          type: str

           private_ipv6_gateway_address  The gateway address for the
                                         VLAN's IPV6 network.
          sample: 2402:9900:111:1195:0:0:0:1
          type: str

           private_ipv6_prefix_size  The prefix size for the VLAN's
                                     IPV6 network.
          sample: 64
          type: int

           status  VLAN status.
          sample: NORMAL
          type: str

