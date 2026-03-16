> MODULE [1mcommunity.general.ilo_redfish_config[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ilo_redfish_config.py)

  Builds Redfish URIs locally and sends them to iLO to set or update a
  configuration attribute.
  For use with HPE iLO operations that require Redfish OEM extensions.

[1mOPTIONS[0m (red indicates it is required):

   [1mattribute_name[0m  Name of the attribute to be configured.
        type: str

   attribute_value  Value of the attribute to be configured.
        default: null
        type: str

   auth_token  Security token for authenticating to iLO.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of iLO.
        type: str

   [1mcategory[0m  Command category to execute on iLO.
        choices: [Manager]
        type: str

   [1mcommand[0m  List of commands to execute on iLO.
        elements: str
        type: list

   password  Password for authenticating to iLO.
        default: null
        type: str

   timeout  Timeout in seconds for HTTP requests to iLO.
        default: 10
        type: int

   username  Username for authenticating to iLO.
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

[1mAUTHOR[0m: Bhavya B (@bhavya06)

[1mEXAMPLES:[0m
- name: Disable WINS Registration
  community.general.ilo_redfish_config:
    category: Manager
    command: SetWINSReg
    baseuri: 15.X.X.X
    username: Admin
    password: Testpass123
    attribute_name: WINSRegistration

- name: Set Time Zone
  community.general.ilo_redfish_config:
    category: Manager
    command: SetTimeZone
    baseuri: 15.X.X.X
    username: Admin
    password: Testpass123
    attribute_name: TimeZone
    attribute_value: Chennai

- name: Set NTP Servers
  community.general.ilo_redfish_config:
    category: Manager
    command: SetNTPServers
    baseuri: 15.X.X.X
    username: Admin
    password: Testpass123
    attribute_name: StaticNTPServers
    attribute_value: X.X.X.X

[1mRETURN VALUES:[0m

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

