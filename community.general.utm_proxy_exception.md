> MODULE [1mcommunity.general.utm_proxy_exception[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_proxy_exception.py)

  Create, update or destroy a reverse_proxy exception entry in SOPHOS
  UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   op      The operand to be used with the entries of the path
           parameter.
        choices: [AND, OR]
        default: AND
        type: str

   path    The paths the exception in the reverse proxy is defined
           for.
        default: []
        elements: str
        type: list

   skip_custom_threats_filters  A list of threats to be skipped.
        default: []
        elements: str
        type: list

   skip_threats_filter_categories  Define which categories of threats
                                   are skipped.
        default: []
        elements: str
        type: list

   skipav  Skip the Antivirus Scanning.
        default: false
        type: bool

   skipbadclients  Block clients with bad reputation.
        default: false
        type: bool

   skipcookie  Skip the Cookie Signing check.
        default: false
        type: bool

   skipform  Enable form hardening.
        default: false
        type: bool

   skipform_missingtoken  Enable form hardening with missing tokens.
        default: false
        type: bool

   skiphtmlrewrite  Protection against SQL.
        default: false
        type: bool

   skiptft  Enable true file type control.
        default: false
        type: bool

   skipurl  Enable static URL hardening.
        default: false
        type: bool

   source  Define which categories of threats are skipped.
        default: []
        elements: str
        type: list

   state   The desired state of the object.
           `present' will create or update an object.
           `absent' will delete an object if it was present.
        choices: [absent, present]
        default: present
        type: str

   status  Status of the exception rule set.
        default: true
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

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Sebastian Schenzel (@RickS-C137)

[1mEXAMPLES:[0m
- name: Create UTM proxy_exception
  community.general.utm_proxy_exception:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestExceptionEntry
    backend: REF_OBJECT_STRING
    state: present

- name: Remove UTM proxy_exception
  community.general.utm_proxy_exception:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestExceptionEntry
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

           comment  The optional comment string.
          type: str

           name  The name of the object.
          type: str

           op  The operand to be used with the entries of the path
               parameter.
          type: str

           path  The paths the exception in the reverse proxy is
                 defined for.
          type: list

           skip_custom_threats_filters  A list of threats to be
                                        skipped.
          type: list

           skip_threats_filter_categories  Define which categories of
                                           threats are skipped.
          type: list

           skipav  Skip the Antivirus Scanning.
          type: bool

           skipbadclients  Block clients with bad reputation.
          type: bool

           skipcookie  Skip the Cookie Signing check.
          type: bool

           skipform  Enable form hardening.
          type: bool

           skipform_missingtoken  Enable form hardening with missing
                                  tokens.
          type: bool

           skiphtmlrewrite  Protection against SQL.
          type: bool

           skiptft  Enable true file type control.
          type: bool

           skipurl  Enable static URL hardening.
          type: bool

           source  Define which categories of threats are skipped.
          type: list

