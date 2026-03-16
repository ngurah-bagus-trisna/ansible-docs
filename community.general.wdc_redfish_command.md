> MODULE [1mcommunity.general.wdc_redfish_command[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/wdc_redfish_command.py)

  Builds Redfish URIs locally and sends them to remote OOB controllers
  to perform an action.
  Manages OOB controller firmware. For example, Firmware Activate,
  Update and Activate.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authentication with OOB controller.
        default: null
        type: str

   baseuri  Base URI of OOB controller. Must include this or `ioms'.
        default: null
        type: str

   [1mcategory[0m  Category to execute on OOB controller.
        type: str

   [1mcommand[0m  List of commands to execute on OOB controller.
        elements: str
        type: list

   ioms    List of IOM FQDNs for the enclosure. Must include this or
           `baseuri'.
        default: null
        elements: str
        type: list

   password  Password for authentication with OOB controller.
        default: null
        type: str

   resource_id  ID of the component to modify, such as `Enclosure',
                `IOModuleAFRU', `PowerSupplyBFRU', `FanExternalFRU3',
                or `FanInternalFRU'.
        default: null
        type: str

   timeout  Timeout in seconds for URL requests to OOB controller.
        default: 10
        type: int

   update_creds  The credentials for retrieving the update image.
        default: null
        type: dict
        suboptions:

           password  The password for retrieving the update image.
          default: null
          type: str

           username  The username for retrieving the update image.
          default: null
          type: str

   update_image_uri  The URI of the image for the update.
        default: null
        type: str

   username  User for authentication with OOB controller.
        default: null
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
      * In the inventory, you can specify baseuri or ioms. See
        the EXAMPLES section.
      * Ioms is a list of FQDNs for the enclosure's IOMs.

[1mAUTHOR[0m: Mike Moerk (@mikemoerk)

[1mEXAMPLES:[0m
- name: Firmware Activate (required after SimpleUpdate to apply the new firmware)
  community.general.wdc_redfish_command:
    category: Update
    command: FWActivate
    ioms: "{{ ioms }}"
    username: "{{ username }}"
    password: "{{ password }}"

- name: Firmware Activate with individual IOMs specified
  community.general.wdc_redfish_command:
    category: Update
    command: FWActivate
    ioms:
      - iom1.wdc.com
      - iom2.wdc.com
    username: "{{ username }}"
    password: "{{ password }}"

- name: Firmware Activate with baseuri specified
  community.general.wdc_redfish_command:
    category: Update
    command: FWActivate
    baseuri: "iom1.wdc.com"
    username: "{{ username }}"
    password: "{{ password }}"


- name: Update and Activate (orchestrates firmware update and activation with a single command)
  community.general.wdc_redfish_command:
    category: Update
    command: UpdateAndActivate
    ioms: "{{ ioms }}"
    username: "{{ username }}"
    password: "{{ password }}"
    update_image_uri: "{{ update_image_uri }}"
    update_creds:
      username: operator
      password: supersecretpwd

- name: Turn on enclosure indicator LED
  community.general.wdc_redfish_command:
    category: Chassis
    resource_id: Enclosure
    command: IndicatorLedOn
    username: "{{ username }}"
    password: "{{ password }}"

- name: Turn off IOM A indicator LED
  community.general.wdc_redfish_command:
    category: Chassis
    resource_id: IOModuleAFRU
    command: IndicatorLedOff
    username: "{{ username }}"
    password: "{{ password }}"

- name: Turn on Power Supply B indicator LED
  community.general.wdc_redfish_command:
    category: Chassis
    resource_id: PowerSupplyBFRU
    command: IndicatorLedOn
    username: "{{ username }}"
    password: "{{ password }}"

- name: Turn on External Fan 3 indicator LED
  community.general.wdc_redfish_command:
    category: Chassis
    resource_id: FanExternalFRU3
    command: IndicatorLedOn
    username: "{{ username }}"
    password: "{{ password }}"

- name: Turn on Internal Fan indicator LED
  community.general.wdc_redfish_command:
    category: Chassis
    resource_id: FanInternalFRU
    command: IndicatorLedOn
    username: "{{ username }}"
    password: "{{ password }}"

- name: Set chassis to Low Power Mode
  community.general.wdc_redfish_command:
    category: Chassis
    resource_id: Enclosure
    command: PowerModeLow

- name: Set chassis to Normal Power Mode
  community.general.wdc_redfish_command:
    category: Chassis
    resource_id: Enclosure
    command: PowerModeNormal

[1mRETURN VALUES:[0m

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

