> MODULE [1mcommunity.general.utm_ca_host_key_cert_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_ca_host_key_cert_info.py)

  Get info for a ca host_key_cert entry in SOPHOS UTM.

[1mOPTIONS[0m (red indicates it is required):

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   state   The desired state of the object.
           `present' will create or update an object.
           `absent' will delete an object if it was present.
        choices: [absent, present]
        default: present
        type: str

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
        details:
        - This action does not modify state.
        support: full
        version_added: 3.3.0
        version_added_collection: community.general

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Stephan Schwarz (@stearz)

[1mEXAMPLES:[0m
- name: Get info for a ca host_key_cert entry
  community.general.utm_ca_host_key_cert_info:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestHostKeyCertEntry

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

           ca  A reference to an existing utm_ca_signing_ca or
               utm_ca_verification_ca object.
          type: str

           certificate  The certificate in PEM format.
          type: str

           comment  Comment string (may be empty string).
          type: str

           encrypted  If encryption is enabled.
          type: bool

           key  Private key in PEM format (may be empty string).
          type: str

           meta  A reference to an existing utm_ca_meta_x509 object.
          type: str

           name  The name of the object.
          type: str

