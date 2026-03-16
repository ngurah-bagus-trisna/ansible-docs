> MODULE [1mcommunity.general.utm_proxy_location[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_proxy_location.py)

  Create, update or destroy a reverse_proxy location entry in SOPHOS
  UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   access_control  Whether to activate the access control for the
                   location.
        choices: ['0', '1']
        default: '0'
        type: str

   allowed_networks  A list of allowed networks.
        default: [REF_NetworkAny]
        elements: str
        type: list

   auth_profile  The reference name of the auth profile.
        default: ''
        type: str

   backend  A list of backends that are connected with this location
            declaration.
        default: []
        elements: str
        type: list

   be_path  The path of the backend.
        default: ''
        type: str

   comment  The optional comment string.
        default: ''
        type: str

   denied_networks  A list of denied network references.
        default: []
        elements: str
        type: list

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   hot_standby  Activate hot standby mode.
        default: false
        type: bool

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   path    The path of the location.
        default: /
        type: str

   state   The desired state of the object.
           `present' will create or update an object.
           `absent' will delete an object if it was present.
        choices: [absent, present]
        default: present
        type: str

   status  Whether the location is active or not.
        default: true
        type: bool

   stickysession_id  The stickysession ID.
        default: ROUTEID
        type: str

   stickysession_status  Enable the stickysession.
        default: false
        type: bool

   [1mutm_host[0m  The REST Endpoint of the Sophos UTM.
        type: str

   utm_port  The port of the REST interface.
        default: 4444
        type: int

   utm_protocol  The protocol of the REST Endpoint.
        choices: [http, https]
        default: https
        type: str

   [1mutm_token[0m  The token used to identify at the REST-API.
              See
              https://www.sophos.com/en-us/medialibrary/PDFs/documentation/UTMonAWS/Sophos-UTM-RESTful-API.pdf?la=en,
              Chapter 2.4.2.
        type: str

   validate_certs  Whether the REST interface's SSL certificate should
                   be verified or not.
        default: true
        type: bool

   websocket_passthrough  Enable the websocket passthrough.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Johannes Brunswicker (@MatrixCrawler)

[1mEXAMPLES:[0m
- name: Create UTM proxy_location
  utm_proxy_backend:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestLocationEntry
    backend: REF_OBJECT_STRING
    state: present

- name: Remove UTM proxy_location
  utm_proxy_backend:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestLocationEntry
    state: absent

[1mRETURN VALUES:[0m

   result  The utm object that was created.
        returned: success
        type: complex
        contains:

           _locked  Whether or not the object is currently locked.
          type: bool

           _ref  The reference name of the object.
          type: str

           _type  The type of the object.
          type: str

           access_control  Whether to use access control state.
          type: str

           allowed_networks  List of allowed network reference names.
          type: list

           auth_profile  The auth profile reference name.
          type: str

           backend  The backend reference name.
          type: str

           be_path  The backend path.
          type: str

           comment  The comment string.
          type: str

           denied_networks  The list of the denied network names.
          type: list

           hot_standby  Use hot standby.
          type: bool

           name  The name of the object.
          type: str

           path  Path name.
          type: str

           status  Whether the object is active or not.
          type: bool

           stickysession_id  The identifier of the stickysession.
          type: str

           stickysession_status  Whether to use stickysession or not.
          type: bool

           websocket_passthrough  Whether websocket passthrough is
                                  used or not.
          type: bool

