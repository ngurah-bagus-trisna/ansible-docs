> MODULE [1mcommunity.general.idrac_redfish_config[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/idrac_redfish_config.py)

  For use with Dell iDRAC operations that require Redfish OEM
  extensions.
  Builds Redfish URIs locally and sends them to remote iDRAC
  controllers to set or update a configuration attribute.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authenticating to iDRAC.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of iDRAC.
        type: str

   [1mcategory[0m  Category to execute on iDRAC.
        type: str

   [1mcommand[0m  List of commands to execute on iDRAC.
            `SetManagerAttributes', `SetLifecycleControllerAttributes'
            and `SetSystemAttributes' are mutually exclusive commands
            when `category' is `Manager'.
        elements: str
        type: list

   manager_attributes  Dictionary of iDRAC attribute name and value
                       pairs to update.
        default: {}
        type: dict

   password  Password for authenticating to iDRAC.
        default: null
        type: str

   resource_id  ID of the System, Manager or Chassis to modify.
        default: null
        type: str

   timeout  Timeout in seconds for HTTP requests to iDRAC.
        default: 10
        type: int

   username  Username for authenticating to iDRAC.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Jose Delarosa (@jose-delarosa)

[1mEXAMPLES:[0m
- name: Enable NTP and set NTP server and Time zone attributes in iDRAC
  community.general.idrac_redfish_config:
    category: Manager
    command: SetManagerAttributes
    resource_id: iDRAC.Embedded.1
    manager_attributes:
      NTPConfigGroup.1.NTPEnable: "Enabled"
      NTPConfigGroup.1.NTP1: "{{ ntpserver1 }}"
      Time.1.Timezone: "{{ timezone }}"
    baseuri: "{{ baseuri }}"
    username: "{{ username}}"
    password: "{{ password }}"

- name: Enable Syslog and set Syslog servers in iDRAC
  community.general.idrac_redfish_config:
    category: Manager
    command: SetManagerAttributes
    resource_id: iDRAC.Embedded.1
    manager_attributes:
      SysLog.1.SysLogEnable: "Enabled"
      SysLog.1.Server1: "{{ syslog_server1 }}"
      SysLog.1.Server2: "{{ syslog_server2 }}"
    baseuri: "{{ baseuri }}"
    username: "{{ username}}"
    password: "{{ password }}"

- name: Configure SNMP community string, port, protocol and trap format
  community.general.idrac_redfish_config:
    category: Manager
    command: SetManagerAttributes
    resource_id: iDRAC.Embedded.1
    manager_attributes:
      SNMP.1.AgentEnable: "Enabled"
      SNMP.1.AgentCommunity: "public_community_string"
      SNMP.1.TrapFormat: "SNMPv1"
      SNMP.1.SNMPProtocol: "All"
      SNMP.1.DiscoveryPort: 161
      SNMP.1.AlertPort: 162
    baseuri: "{{ baseuri }}"
    username: "{{ username}}"
    password: "{{ password }}"

- name: Enable CSIOR
  community.general.idrac_redfish_config:
    category: Manager
    command: SetLifecycleControllerAttributes
    resource_id: iDRAC.Embedded.1
    manager_attributes:
      LCAttributes.1.CollectSystemInventoryOnRestart: "Enabled"
    baseuri: "{{ baseuri }}"
    username: "{{ username}}"
    password: "{{ password }}"

- name: Set Power Supply Redundancy Policy to A/B Grid Redundant
  community.general.idrac_redfish_config:
    category: Manager
    command: SetSystemAttributes
    resource_id: iDRAC.Embedded.1
    manager_attributes:
      ServerPwr.1.PSRedPolicy: "A/B Grid Redundant"
    baseuri: "{{ baseuri }}"
    username: "{{ username}}"
    password: "{{ password }}"

[1mRETURN VALUES:[0m

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

