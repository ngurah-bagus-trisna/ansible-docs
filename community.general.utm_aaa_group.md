> MODULE [1mcommunity.general.utm_aaa_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/utm_aaa_group.py)

  Create, update or destroy an aaa group object in Sophos UTM.
  This module needs to have the REST Ability of the UTM to be
  activated.

[1mOPTIONS[0m (red indicates it is required):

   adirectory_groups  List of adirectory group strings.
        default: []
        elements: str
        type: list

   adirectory_groups_sids  Dictionary of group sids.
        default: {}
        type: dict

   backend_match  The backend for the group.
        choices: [none, adirectory, edirectory, radius, tacacs, ldap]
        default: none
        type: str

   comment  Comment that describes the AAA group.
        default: ''
        type: str

   dynamic  Group type. Is static if none is selected.
        choices: [none, ipsec_dn, directory_groups]
        default: none
        type: str

   edirectory_groups  List of edirectory group strings.
        default: []
        elements: str
        type: list

   headers  A dictionary of additional headers to be sent to POST and
            PUT requests.
            Is needed for some modules.
        default: {}
        type: dict

   ipsec_dn  The ipsec dn string.
        default: ''
        type: str

   ldap_attribute  The ldap attribute to check against.
        default: ''
        type: str

   ldap_attribute_value  The ldap attribute value to check against.
        default: ''
        type: str

   members  A list of user ref names (aaa/user).
        default: []
        elements: str
        type: list

   [1mname[0m    The name of the object. Will be used to identify the entry.
        type: str

   network  The network reference name. The objects contains the known
            IP addresses for the authentication object (network/aaa).
        default: ''
        type: str

   radius_groups  A list of radius group strings.
        default: []
        elements: str
        type: list

   state   The desired state of the object.
           `present' will create or update an object.
           `absent' will delete an object if it was present.
        choices: [absent, present]
        default: present
        type: str

   tacacs_groups  A list of tacacs group strings.
        default: []
        elements: str
        type: list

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
- name: Create UTM aaa_group
  community.general.utm_aaa_group:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestAAAGroupEntry
    backend_match: ldap
    dynamic: directory_groups
    ldap_attributes: memberof
    ldap_attributes_value: "cn=groupname,ou=Groups,dc=mydomain,dc=com"
    network: REF_OBJECT_STRING
    state: present

- name: Remove UTM aaa_group
  community.general.utm_aaa_group:
    utm_host: sophos.host.name
    utm_token: abcdefghijklmno1234
    name: TestAAAGroupEntry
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

           adirectory_groups  List of Active Directory Groups.
          type: str

           adirectory_groups_sids  List of Active Directory Groups
                                   SIDS.
          type: list

           backend_match  The backend to use.
          type: str

           comment  The comment string.
          type: str

           dynamic  Whether the group match is ipsec_dn or
                    directory_group.
          type: str

           edirectory_groups  List of eDirectory Groups.
          type: str

           ipsec_dn  Ipsec_dn identifier to match.
          type: str

           ldap_attribute  The LDAP Attribute to match against.
          type: str

           ldap_attribute_value  The LDAP Attribute Value to match
                                 against.
          type: str

           members  List of member identifiers of the group.
          type: list

           name  The name of the object.
          type: str

           network  The identifier of the network (network/aaa).
          type: str

           radius_group  The radius group identifier.
          type: str

           tacacs_group  The tacacs group identifier.
          type: str

