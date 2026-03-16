> MODULE [1mcommunity.general.ldap_attrs[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ldap_attrs.py)

  Add or remove multiple LDAP attribute values.

[1mOPTIONS[0m (red indicates it is required):

   [1mattributes[0m  The attribute(s) and value(s) to add or remove.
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

   ordered  If `true', prepend list values with X-ORDERED index
            numbers in all attributes specified in the current task.
            This is useful mostly with `olcAccess' attribute to easily
            manage LDAP Access Control Lists.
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

   state   The state of the attribute values. If `present', all given
           attribute values will be added if they are missing. If
           `absent', all given attribute values will be removed if
           present. If `exact', the set of attribute values will be
           forced to exactly those provided and no others. If
           `state=exact' and the attribute value is empty, all values
           for this attribute will be removed.
        choices: [present, absent, exact]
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
        support: full
        version_added: 8.5.0
        version_added_collection: community.general

[1mNOTES:[0m
      * This only deals with attributes on existing entries. To
        add or remove whole entries, see
        community.general.ldap_entry.
      * For `state=present' and `state=absent', all value
        comparisons are performed on the server for maximum
        accuracy. For `state=exact', values have to be compared
        in Python, which obviously ignores LDAP matching rules.
        This should work out in most cases, but it is
        theoretically possible to see spurious changes when
        target and actual values are semantically identical but
        lexically distinct.
      * The default authentication settings will attempt to use
        a SASL EXTERNAL bind over a UNIX domain socket. This
        works well with the default Ubuntu install for example,
        which includes a `cn=peercred,cn=external,cn=auth' ACL
        rule allowing root to modify the server configuration.
        If you need to use a simple bind to access your server,
        pass the credentials in `bind_dn' and `bind_pw'.

[1mREQUIREMENTS:[0m  python-ldap


[1mAUTHOR[0m: Jiri Tyr (@jtyr), Alexander Korinek (@noles), Maciej Delmanowski (@drybjed)

[1mEXAMPLES:[0m
- name: Configure directory number 1 for example.com
  community.general.ldap_attrs:
    dn: olcDatabase={1}hdb,cn=config
    attributes:
      olcSuffix: dc=example,dc=com
    state: exact

# The complex argument format is required here to pass a list of ACL strings.
- name: Set up the ACL
  community.general.ldap_attrs:
    dn: olcDatabase={1}hdb,cn=config
    attributes:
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
    state: exact

# An alternative approach with automatic X-ORDERED numbering
- name: Set up the ACL
  community.general.ldap_attrs:
    dn: olcDatabase={1}hdb,cn=config
    attributes:
      olcAccess:
        - >-
          to attrs=userPassword,shadowLastChange
          by self write
          by anonymous auth
          by dn="cn=admin,dc=example,dc=com" write
          by * none'
        - >-
          to dn.base="dc=example,dc=com"
          by dn="cn=admin,dc=example,dc=com" write
          by * read
    ordered: true
    state: exact

- name: Declare some indexes
  community.general.ldap_attrs:
    dn: olcDatabase={1}hdb,cn=config
    attributes:
      olcDbIndex:
        - objectClass eq
        - uid eq

- name: Set up a root user, which we can use later to bootstrap the directory
  community.general.ldap_attrs:
    dn: olcDatabase={1}hdb,cn=config
    attributes:
      olcRootDN: cn=root,dc=example,dc=com
      olcRootPW: "{SSHA}tabyipcHzhwESzRaGA7oQ/SDoBZQOGND"
    state: exact

- name: Remove an attribute with a specific value
  community.general.ldap_attrs:
    dn: uid=jdoe,ou=people,dc=example,dc=com
    attributes:
      description: "An example user account"
    state: absent
    server_uri: ldap://localhost/
    bind_dn: cn=admin,dc=example,dc=com
    bind_pw: password

- name: Remove specified attribute(s) from an entry
  community.general.ldap_attrs:
    dn: uid=jdoe,ou=people,dc=example,dc=com
    attributes:
      description: []
    state: exact
    server_uri: ldap://localhost/
    bind_dn: cn=admin,dc=example,dc=com
    bind_pw: password

[1mRETURN VALUES:[0m

   modlist  List of modified parameters.
        returned: success
        sample: [[2, olcRootDN, ['cn=root,dc=example,dc=com']]]
        type: list

