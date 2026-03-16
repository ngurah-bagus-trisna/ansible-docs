> MODULE [1mcommunity.general.utm_proxy_frontend[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_proxy_frontend.py)

  Create, update or destroy a reverse_proxy frontend entry in Sophos
  UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   add_content_type_header  Whether to add the content type header or
                            not.
        default: false
        type: bool

   address  The reference name of the network/interface_address
            object.
        default: REF_DefaultInternalAddress
        type: str

   allowed_networks  A list of reference names for the allowed
                     networks.
        default: [REF_NetworkAny]
        elements: str
        type: list

   certificate  The reference name of the ca/host_key_cert object.
        default: ''
        type: str

   comment  An optional comment to add to the object.
        default: ''
        type: str

   disable_compression  Whether to enable the compression.
        default: false
        type: bool

   domain  A list of domain names for the frontend object.
        default: null
        elements: str
        type: list

   exceptions  A list of exception ref names
               (reverse_proxy/exception).
        default: []
        elements: str
        type: list

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   htmlrewrite  Whether to enable html rewrite or not.
        default: false
        type: bool

   htmlrewrite_cookies  Whether to enable html rewrite cookie or not.
        default: false
        type: bool

   implicitredirect  Whether to enable implicit redirection or not.
        default: false
        type: bool

   lbmethod  Which loadbalancer method should be used.
        choices: ['', bybusyness, bytraffic, byrequests]
        default: bybusyness
        type: str

   locations  A list of location ref names (reverse_proxy/location).
        default: []
        elements: str
        type: list

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   port    The frontend http port.
        default: 80
        type: int

   preservehost  Whether to preserve host header.
        default: false
        type: bool

   profile  The reference string of the reverse_proxy/profile.
        default: ''
        type: str

   state   The desired state of the object.
           `present' will create or update an object.
           `absent' will delete an object if it was present.
        choices: [absent, present]
        default: present
        type: str

   status  Whether to activate the frontend entry or not.
        default: true
        type: bool

   type    Which protocol should be used.
        choices: [http, https]
        default: http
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

   xheaders  Whether to pass the host header or not.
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
- name: Create utm proxy_frontend
  community.general.utm_proxy_frontend:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestFrontendEntry
    host: REF_OBJECT_STRING
    state: present

- name: Remove utm proxy_frontend
  community.general.utm_proxy_frontend:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestFrontendEntry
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

           add_content_type_header  Whether to add the content type
                                    header.
          type: bool

           address  The reference name of the address.
          type: str

           allowed_networks  List of reference names of networks
                             associated.
          type: list

           certificate  Reference name of certificate
                        (ca/host_key_cert).
          type: str

           comment  The comment string.
          type: str

           disable_compression  State of compression support.
          type: bool

           domain  List of hostnames.
          type: list

           exceptions  List of associated proxy exceptions.
          type: list

           htmlrewrite  State of html rewrite.
          type: bool

           htmlrewrite_cookies  Whether the HTML rewrite cookie is
                                set.
          type: bool

           implicitredirect  Whether to use implicit redirection.
          type: bool

           lbmethod  The method of loadbalancer to use.
          type: str

           locations  The reference names of reverse_proxy/locations
                      associated with the object.
          type: list

           name  The name of the object.
          type: str

           port  The port of the frontend connection.
          type: int

           preservehost  Preserve host header.
          type: bool

           profile  The associated reverse_proxy/profile.
          type: str

           status  Whether the frontend object is active or not.
          type: bool

           type  The connection type.
          type: str

           xheaders  The xheaders state.
          type: bool

