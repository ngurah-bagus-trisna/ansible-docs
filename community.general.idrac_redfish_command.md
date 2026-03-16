> MODULE [1mcommunity.general.idrac_redfish_command[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/idrac_redfish_command.py)

  Builds Redfish URIs locally and sends them to remote OOB controllers
  to perform an action.
  For use with Dell iDRAC operations that require Redfish OEM
  extensions.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authenticating to iDRAC.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of iDRAC.
        type: str

   [1mcategory[0m  Category to execute on iDRAC.
        type: str

   [1mcommand[0m  List of commands to execute on iDRAC.
        elements: str
        type: list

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
- name: Create BIOS configuration job (schedule BIOS setting update)
  community.general.idrac_redfish_command:
    category: Systems
    command: CreateBiosConfigJob
    resource_id: System.Embedded.1
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

[1mRETURN VALUES:[0m

   msg     Message with action result or error description.
        returned: always
        sample: Action was successful
        type: str

   return_values  Dictionary containing command-specific response data
                  from the action.
        returned: on success
        sample:
          job_id: /redfish/v1/Managers/iDRAC.Embedded.1/Jobs/JID_471269252011
        type: dict

