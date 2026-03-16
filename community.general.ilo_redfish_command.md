> MODULE [1mcommunity.general.ilo_redfish_command[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ilo_redfish_command.py)

  Builds Redfish URIs locally and sends them to remote OOB controllers
  to perform an action.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authenticating to iLO.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of OOB controller.
        type: str

   [1mcategory[0m  Category to execute on OOB controller.
        choices: [Systems]
        type: str

   [1mcommand[0m  List of commands to execute on OOB controller.
        elements: str
        type: list

   password  Password for authenticating to iLO.
        default: null
        type: str

   timeout  Timeout in seconds for HTTP requests to iLO.
        default: 60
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

[1mAUTHOR[0m: Varni H P (@varini-hp)

[1mEXAMPLES:[0m
- name: Wait for iLO Reboot Completion
  community.general.ilo_redfish_command:
    category: Systems
    command: WaitforiLORebootCompletion
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"

[1mRETURN VALUES:[0m

   ilo_redfish_command  Returns the status of the operation performed
                        on the iLO.
        returned: always
        type: dict
        contains:

           WaitforiLORebootCompletion  Returns the output msg and
                                       whether the function executed
                                       successfully.
          type: dict
          contains:

             msg  Status of the operation performed on the iLO.
            type: str

             ret  Return `true'/`false' based on whether the operation
                  was performed successfully.
            type: bool

