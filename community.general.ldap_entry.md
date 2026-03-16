> MODULE [1mcommunity.general.ldap_entry[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ldap_entry.py)

  Add or remove LDAP entries. This module only asserts the existence
  or non-existence of an LDAP entry, not its attributes. To assert the
  attribute values of an entry, see community.general.ldap_attrs.

[1mOPTIONS[0m (red indicates it is required):

   attributes  If `state=present', attributes necessary to create an
               entry. Existing entries are never modified. To assert
               specific attribute values on an existing entry, use
               community.general.ldap_attrs module instead.
               Each attribute value can be a string for single-valued
               attributes or a list of strings for multi-valued
               attributes.
               If you specify values for this option in YAML, please
               note that you can improve readability for long string
               values by using YAML block modifiers as seen in the
               examples for this module.
               Note that when using values that YAML/ansible-core
               interprets as other types, like `yes', `no' (booleans),
               or `2.10' (float), make sure to quote them if these are
               meant to be strings. Otherwise the wrong values may be
               sent to LDAP.
        default: {}
        type: dict

   bind_dn  A DN to bind with. Try to use a SASL bind with the
            EXTERNAL mechanism as default when this parameter is
            omitted.
            Use an anonymous bind if the parameter is blank.
        default: null
        type: str

   bind_pw  The password to use with `bind_dn'.
        default: ''
        type: str

   ca_path  Set the path to PEM file with CA certs.
        default: null
        type: path

   client_cert  PEM formatted certificate chain file to be used for
                SSL client authentication.
                Required if `client_key' is defined.
        default: null
        type: path

   client_key  PEM formatted file that contains your private key to be
               used for SSL client authentication.
               Required if `client_cert' is defined.
        default: null
        type: path

   [1mdn[0m      The DN of the entry to add or remove.
        type: str

   objectClass  If `state=present', value or list of values to use
                when creating the entry. It can either be a string or
                an actual list of strings.
        default: null
        elements: str
        type: list

   recursive  If `state=delete', a flag indicating whether a single
              entry or the whole branch must be deleted.
        default: false
        type: bool

   referrals_chasing  Set the referrals chasing behavior.
                      `anonymous' follow referrals anonymously. This
                      is the default behavior.
                      `disabled' disable referrals chasing. This sets
                      `OPT_REFERRALS' to off.
        choices: [disabled, anonymous]
        default: anonymous
        type: str

   sasl_class  The class to use for SASL authentication.
        choices: [external, gssapi]
        default: external
        type: str

   server_uri  The `server_uri' parameter may be a comma- or
               whitespace-separated list of URIs containing only the
               schema, the host, and the port fields.
               The default value lets the underlying LDAP client
               library look for a UNIX domain socket in its default
               location.
               Note that when using multiple URIs you cannot determine
               to which URI your client gets connected.
               For URIs containing additional fields, particularly
               when using commas, behavior is undefined.
        default: ldapi:///
        type: str

   start_tls  Use the START_TLS LDAP extension if set to `true'.
        default: false
        type: bool

   state   The target state of the entry.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  If set to `false', SSL certificates will not be
                   validated.
                   This should only be used on sites using self-signed
                   certificates.
        default: true
        type: bool

   xorder_discovery  Set the behavior on how to process Xordered DNs.
                     `enable' will perform a `ONELEVEL' search below
                     the superior RDN to find the matching DN.
                     `disable' will always use the DN unmodified (as
                     passed by the `dn' parameter).
                     `auto' will only perform a search if the first
                     RDN does not contain an index number (`{x}').
        choices: [enable, auto, disable]
        default: auto
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * The default authentication settings will attempt to use
        a SASL EXTERNAL bind over a UNIX domain socket. This
        works well with the default Ubuntu install for example,
        which includes a `cn=peercred,cn=external,cn=auth' ACL
        rule allowing root to modify the server configuration.
        If you need to use a simple bind to access your server,
        pass the credentials in `bind_dn' and `bind_pw'.

[1mREQUIREMENTS:[0m  python-ldap


[1mAUTHOR[0m: Jiri Tyr (@jtyr)

[1mEXAMPLES:[0m
- name: Make sure we have a parent entry for users
  community.general.ldap_entry:
    dn: ou=users,dc=example,dc=com
    objectClass: organizationalUnit

- name: Make sure we have an admin user
  community.general.ldap_entry:
    dn: cn=admin,dc=example,dc=com
    objectClass:
      - simpleSecurityObject
      - organizationalRole
    attributes:
      description: An LDAP administrator
      userPassword: "{SSHA}tabyipcHzhwESzRaGA7oQ/SDoBZQOGND"

- name: Set possible values for attributes elements
  community.general.ldap_entry:
    dn: cn=admin,dc=example,dc=com
    objectClass:
      - simpleSecurityObject
      - organizationalRole
    attributes:
      description: An LDAP Administrator
      roleOccupant:
        - cn=Chocs Puddington,ou=Information Technology,dc=example,dc=com
        - cn=Alice Stronginthebrain,ou=Information Technology,dc=example,dc=com
      olcAccess:
        - >-
          {0}to attrs=userPassword,shadowLastChange
          by self write
          by anonymous auth
          by dn="cn=admin,dc=example,dc=com" write
          by * none'
        - >-
          {1}to dn.base="dc=example,dc=com"
          by dn="cn=admin,dc=example,dc=com" write
          by * read

- name: Get rid of an old entry
  community.general.ldap_entry:
    dn: ou=stuff,dc=example,dc=com
    state: absent
    server_uri: ldap://localhost/
    bind_dn: cn=admin,dc=example,dc=com
    bind_pw: password

#
# The same as in the previous example but with the authentication details
# stored in the ldap_auth variable:
#
# ldap_auth:
#   server_uri: ldap://localhost/
#   bind_dn: cn=admin,dc=example,dc=com
#   bind_pw: password
#
# In the example below, 'args' is a task keyword, passed at the same level as the module
- name: Get rid of an old entry
  community.general.ldap_entry:
    dn: ou=stuff,dc=example,dc=com
    state: absent
  args: "{{ ldap_auth }}"

