> MODULE [1mcommunity.general.ldap_search[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ldap_search.py)

  Return the results of an LDAP search.

[1mOPTIONS[0m (red indicates it is required):

   attrs   A list of attributes for limiting the result. Use an actual
           list or a comma-separated string.
        default: null
        elements: str
        type: list

   base64_attributes  If provided, all attribute values returned that
                      are listed in this option will be Base64
                      encoded.
                      If the special value `*' appears in this list,
                      all attributes will be Base64 encoded.
                      All other attribute values will be converted to
                      UTF-8 strings. If they contain binary data,
                      please note that invalid UTF-8 bytes will be
                      omitted.
        default: null
        elements: str
        type: list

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

   [1mdn[0m      The LDAP DN to search in.
        type: str

   filter  Used for filtering the LDAP search result.
        default: (objectClass=*)
        type: str

   page_size  The page size when performing a simple paged result
              search (RFC 2696). This setting can be tuned to reduce
              issues with timeouts and server limits.
              Setting the page size to `0' (default) disables paged
              searching.
        default: 0
        type: int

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

   schema  Set to `true' to return the full attribute schema of
           entries, not their attribute values. Overrides `attrs' when
           provided.
        default: false
        type: bool

   scope   The LDAP scope to use.
           `subordinate' requires the LDAPv3 subordinate feature
           extension.
           `children' is equivalent to a "subtree" scope.
        choices: [base, onelevel, subordinate, children]
        default: base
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


[1mAUTHOR[0m: Sebastian Pfahl (@eryx12o45)

[1mEXAMPLES:[0m
- name: Return all entries within the 'groups' organizational unit.
  community.general.ldap_search:
    dn: "ou=groups,dc=example,dc=com"
  register: ldap_groups

- name: Return GIDs for all groups
  community.general.ldap_search:
    dn: "ou=groups,dc=example,dc=com"
    scope: "onelevel"
    attrs:
      - "gidNumber"
  register: ldap_group_gids

