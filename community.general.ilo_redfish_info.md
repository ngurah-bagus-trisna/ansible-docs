> MODULE [1mcommunity.general.ilo_redfish_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ilo_redfish_info.py)

  Builds Redfish URIs locally and sends them to iLO to get information
  back.
  For use with HPE iLO operations that require Redfish OEM extensions.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Security token for authenticating to iLO.
        default: null
        type: str

   [1mbaseuri[0m  Base URI of iLO.
        type: str

   [1mcategory[0m  List of categories to execute on iLO.
        elements: str
        type: list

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
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Bhavya B (@bhavya06)

[1mEXAMPLES:[0m
- name: Get iLO Sessions
  community.general.ilo_redfish_info:
    category: Sessions
    command: GetiLOSessions
    baseuri: "{{ baseuri }}"
    username: "{{ username }}"
    password: "{{ password }}"
  register: result_sessions

[1mRETURN VALUES:[0m

   ilo_redfish_info  Returns iLO sessions.
        returned: always
        type: dict
        contains:

           GetiLOSessions  Returns the iLO session msg and whether the
                           function executed successfully.
          type: dict
          contains:

             msg  Information of all active iLO sessions.
            elements: dict
            type: list
            contains:

               Description  Provides a description of the resource.
              type: str

               Id  The sessionId.
              type: str

               Name  The name of the resource.
              type: str

               UserName  Name to use to log in to the management
                         processor.
              type: str

             ret  Check variable to see if the information was
                  successfully retrieved.
            type: bool

