> MODULE [1mcommunity.general.utm_ca_host_key_cert[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_ca_host_key_cert.py)

  Create, update or destroy a ca host_key_cert entry in SOPHOS UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   [1mca[0m      A reference to an existing utm_ca_signing_ca or
           utm_ca_verification_ca object.
        type: str

   [1mcertificate[0m  The certificate in PEM format.
        type: str

   comment  Optional comment string.
        default: null
        type: str

   encrypted  Optionally enable encryption.
        default: false
        type: bool

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   key     Optional private key in PEM format.
        default: null
        type: str

   [1mmeta[0m    A reference to an existing utm_ca_meta_x509 object.
        type: str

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
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Stephan Schwarz (@stearz)

[1mEXAMPLES:[0m
- name: Create a ca_host_key_cert entry
  community.general.utm_ca_host_key_cert:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestHostKeyCertEntry
    ca: REF_ca/signing_ca_OBJECT_STRING
    meta: REF_ca/meta_x509_OBJECT_STRING
    certificate: |
      --- BEGIN CERTIFICATE ---
      . . .
       . . .
      . . .
      --- END CERTIFICATE ---
    state: present

- name: Remove a ca_host_key_cert entry
  community.general.utm_ca_host_key_cert:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestHostKeyCertEntry
    state: absent

- name: Read a ca_host_key_cert entry
  community.general.utm_ca_host_key_cert:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestHostKeyCertEntry
    state: info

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

