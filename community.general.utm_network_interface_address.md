> MODULE [1mcommunity.general.utm_network_interface_address[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_network_interface_address.py)

  Create, update or destroy a network/interface_address object in
  SOPHOS UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   [1maddress[0m  The ip4 address of the network/interface_address object.
        type: str

   address6  The ip6 address of the network/interface_address object.
        default: null
        type: str

   comment  An optional comment to add to the object.
        default: ''
        type: str

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   resolved  Whether or not the object is resolved.
        default: null
        type: bool

   resolved6  Whether or not the object is resolved.
        default: null
        type: bool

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

[1mAUTHOR[0m: Juergen Wiebe (@steamx)

[1mEXAMPLES:[0m
- name: Create a network interface address
  utm_proxy_backend:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestNetworkInterfaceAddress
    address: 0.0.0.0
    state: present

- name: Remove a network interface address
  network_interface_address:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestNetworkInterfaceAddress
    address: 0.0.0.0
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

           address  The ip4 address of the network/interface_address
                    object.
          type: str

           address6  The ip6 address of the network/interface_address
                     object.
          type: str

           comment  The comment string.
          type: str

           name  The name of the object.
          type: str

           resolved  Whether or not the object is resolved.
          type: bool

           resolved6  Whether or not the object is resolved.
          type: bool

