> MODULE [1mcommunity.general.ldap_inc[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ldap_inc.py)

  Atomically increments the value of an attribute and return its new
  value.

[1mOPTIONS[0m (red indicates it is required):

   [1mattribute[0m  The attribute to increment.
        type: str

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

   [1mdn[0m      The DN entry containing the attribute to increment.
        type: str

   increment  The value of the increment to apply.
        default: 1
        type: int

   method  If `auto', the module determines automatically the method
           to use.
           If `rfc4525' or `legacy' force to use the corresponding
           method.
        choices: [auto, rfc4525, legacy]
        default: auto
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
      * When implemented by the directory server, the module
        uses the ModifyIncrement extension defined in RFC4525
        <https://www.rfc-editor.org/rfc/rfc4525.html> and the
        control PostRead. This extension and the control are
        implemented in OpenLdap but not all directory servers
        implement them. In this case, the module automatically
        uses a more classic method based on two phases, first
        the current value is read then the modify operation
        remove the old value and add the new one in a single
        request. If the value has changed by a concurrent call
        then the remove action will fail. Then the sequence is
        retried 3 times before raising an error to the playbook.
        In an heavy modification environment, the module does
        not guarante to be systematically successful.
      * This only deals with integer attribute of an existing
        entry. To modify attributes of an entry, see
        community.general.ldap_attrs or to add or remove whole
        entries, see community.general.ldap_entry.
      * The default authentication settings will attempt to use
        a SASL EXTERNAL bind over a UNIX domain socket. This
        works well with the default Ubuntu install for example,
        which includes a `cn=peercred,cn=external,cn=auth' ACL
        rule allowing root to modify the server configuration.
        If you need to use a simple bind to access your server,
        pass the credentials in `bind_dn' and `bind_pw'.

[1mREQUIREMENTS:[0m  python-ldap


[1mAUTHOR[0m: Philippe Duveau (@pduveau)

[1mEXAMPLES:[0m
- name: Increments uidNumber 1 Number for example.com
  community.general.ldap_inc:
    dn: "cn=uidNext,ou=unix-management,dc=example,dc=com"
    attribute: "uidNumber"
    increment: "1"
  register: ldap_uidNumber_sequence

- name: Modifies the user to define its identification number (uidNumber) when incrementation is successful
  community.general.ldap_attrs:
    dn: "cn=john,ou=posix-users,dc=example,dc=com"
    state: present
    attributes:
      - uidNumber: "{{ ldap_uidNumber_sequence.value }}"
  when: ldap_uidNumber_sequence.incremented

[1mRETURN VALUES:[0m

   attribute  The name of the attribute that was incremented.
        returned: success
        sample: uidNumber
        type: str

   incremented  It is set to `true' if the attribute value has
                changed.
        returned: success
        sample: true
        type: bool

   rfc4525  Is `true' if the method used to increment is based on
            RFC4525, `false' if legacy.
        returned: success
        sample: true
        type: bool

   value   The new value after incrementing.
        returned: success
        sample: '2'
        type: str

