> MODULE [1mcommunity.general.utm_dns_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_dns_host.py)

  Create, update or destroy a DNS entry in SOPHOS UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   address  The IPV4 Address of the entry. Can be left empty for
            automatic resolving.
        default: 0.0.0.0
        type: str

   address6  The IPV6 Address of the entry. Can be left empty for
             automatic resolving.
        default: '::'
        type: str

   comment  An optional comment to add to the DNS host object.
        default: ''
        type: str

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   hostname  The hostname for the DNS host object.
        default: null
        type: str

   interface  The reference name of the interface to use. If not
              provided the default interface is used.
        default: ''
        type: str

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   resolved  Whether the hostname's ipv4 address is already resolved
             or not.
        default: false
        type: bool

   resolved6  Whether the hostname's ipv6 address is already resolved
              or not.
        default: false
        type: bool

   state   The desired state of the object.
           `present' will create or update an object.
           `absent' will delete an object if it was present.
        choices: [absent, present]
        default: present
        type: str

   timeout  The timeout for the UTM to resolve the IP address for the
            hostname again.
        default: 0
        type: int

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

[1mAUTHOR[0m: Johannes Brunswicker (@MatrixCrawler)

[1mEXAMPLES:[0m
- name: Create UTM dns host entry
  community.general.utm_dns_host:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestDNSEntry
    hostname: testentry.some.tld
    state: present

- name: Remove UTM dns host entry
  community.general.utm_dns_host:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestDNSEntry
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

           address  The ipv4 address of the object.
          type: str

           address6  The ipv6 address of the object.
          type: str

           comment  The comment string.
          type: str

           hostname  The hostname of the object.
          type: str

           interface  The reference name of the interface the object
                      is associated with.
          type: str

           name  The name of the object.
          type: str

           resolved  Whether the ipv4 address is resolved or not.
          type: bool

           resolved6  Whether the ipv6 address is resolved or not.
          type: bool

           timeout  The timeout until a new resolving will be
                    attempted.
          type: int

