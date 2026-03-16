> MODULE [1mcommunity.general.ldap_passwd[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ldap_passwd.py)

  Set a password for an LDAP entry. This module only asserts that a
  given password is valid for a given entry. To assert the existence
  of an entry, see community.general.ldap_entry.

[1mOPTIONS[0m (red indicates it is required):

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

   passwd  The (plaintext) password to be set for `dn'.
        default: null
        type: str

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


[1mAUTHOR[0m: Keller Fuchs (@KellerFuchs)

[1mEXAMPLES:[0m
- name: Set a password for the admin user
  community.general.ldap_passwd:
    dn: cn=admin,dc=example,dc=com
    passwd: "{{ vault_secret }}"

- name: Setting passwords in bulk
  community.general.ldap_passwd:
    dn: "{{ item.key }}"
    passwd: "{{ item.value }}"
  with_dict:
    alice: alice123123
    bob: "|30b!"
    admin: "{{ vault_secret }}"

[1mRETURN VALUES:[0m

   modlist  List of modified parameters.
        returned: success
        sample: [[2, olcRootDN, ['cn=root,dc=example,dc=com']]]
        type: list

