> MODULE [1mcommunity.general.wdc_redfish_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/wdc_redfish_info.py)

  Builds Redfish URIs locally and sends them to remote OOB controllers
  to get information back.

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

   timeout  Timeout in seconds for URL requests to OOB controller.
        default: 10
        type: int

   username  User for authentication with OOB controller.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * In the inventory, you can specify baseuri or ioms. See
        the EXAMPLES section.
      * Ioms is a list of FQDNs for the enclosure's IOMs.

[1mAUTHOR[0m: Mike Moerk (@mikemoerk)

[1mEXAMPLES:[0m
- name: Get Simple Update Status with individual IOMs specified
  community.general.wdc_redfish_info:
    category: Update
    command: SimpleUpdateStatus
    ioms:
      - iom1.wdc.com
      - iom2.wdc.com
    username: "{{ username }}"
    password: "{{ password }}"
  register: result

- name: Print fetched information
  ansible.builtin.debug:
    msg: "{{ result.redfish_facts.simple_update_status.entries | to_nice_json }}"

- name: Get Simple Update Status with baseuri specified
  community.general.wdc_redfish_info:
    category: Update
    command: SimpleUpdateStatus
    baseuri: "iom1.wdc.com"
    username: "{{ username }}"
    password: "{{ password }}"
  register: result

- name: Print fetched information
  ansible.builtin.debug:
    msg: "{{ result.redfish_facts.simple_update_status.entries | to_nice_json }}"

[1mRETURN VALUES:[0m

   Description  Firmware update status description.
        returned: always
        sample: Ready for FW update
        type: str

   ErrorCode  Numeric error code for firmware update status. Non-zero
              indicates an error condition.
        returned: always
        sample: 0
        type: int

   EstimatedRemainingMinutes  Estimated number of minutes remaining in
                              firmware update operation.
        returned: always
        sample: 20
        type: int

   StatusCode  Firmware update status code.
        returned: always
        sample: 2
        type: int

