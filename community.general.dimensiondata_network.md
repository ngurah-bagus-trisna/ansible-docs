> MODULE [1mcommunity.general.dimensiondata_network[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dimensiondata_network.py)

  Create, update, and delete MCP 1.0 & 2.0 networks.

[1mOPTIONS[0m (red indicates it is required):

   description  Additional description of the network domain.
        default: null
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

   [1mname[0m    The name of the network domain to create.
        type: str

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

   service_plan  The service plan, either "ESSENTIALS" or "ADVANCED".
                 MCP 2.0 Only.
        choices: [ESSENTIALS, ADVANCED]
        default: ESSENTIALS
        type: str

   state   Should the resource be present or absent.
        choices: [present, absent]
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

[1mAUTHOR[0m: Aimon Bustardo (@aimonb)

[1mEXAMPLES:[0m
- name: Create an MCP 1.0 network
  community.general.dimensiondata_network:
    region: na
    location: NA5
    name: mynet

- name: Create an MCP 2.0 network
  community.general.dimensiondata_network:
    region: na
    mcp_user: my_user
    mcp_password: my_password
    location: NA9
    name: mynet
    service_plan: ADVANCED

- name: Delete a network
  community.general.dimensiondata_network:
    region: na
    location: NA1
    name: mynet
    state: absent

[1mRETURN VALUES:[0m

   network  Dictionary describing the network.
        returned: On success when `state=present'.
        type: complex
        contains:

           description  Network description.
          sample: My network description
          type: str

           id  Network ID.
          sample: 8c787000-a000-4050-a215-280893411a7d
          type: str

           location  Datacenter location.
          sample: NA3
          type: str

           multicast  Multicast enabled? (MCP 1.0 only).
          sample: false
          type: bool

           name  Network name.
          sample: My network
          type: str

           private_net  Private network subnet. (MCP 1.0 only).
          sample: 10.2.3.0
          type: str

           status  Network status. (MCP 2.0 only).
          sample: NORMAL
          type: str

