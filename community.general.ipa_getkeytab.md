> MODULE [1mcommunity.general.ipa_getkeytab[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_getkeytab.py)

  Manage keytab file with `ipa-getkeytab' utility.
  See
  https://manpages.ubuntu.com/manpages/jammy/man1/ipa-getkeytab.1.html
  for reference.

[1mOPTIONS[0m (red indicates it is required):

   bind_dn  The LDAP DN to bind as when retrieving a keytab without
            Kerberos credentials.
            Generally used with the `bind_pw' option.
        default: null
        type: str

   bind_pw  The LDAP password to use when not binding with Kerberos.
        default: null
        type: str

   ca_cert  The path to the IPA CA certificate used to validate
            LDAPS/STARTTLS connections.
        default: null
        type: path

   encryption_types  The list of encryption types to use to generate
                     keys.
                     It will use local client defaults if not
                     provided.
                     Valid values depend on the Kerberos library
                     version and configuration.
        default: null
        type: str

   force   Force recreation if exists already.
        default: null
        type: bool

   ipa_host  The IPA server to retrieve the keytab from (FQDN).
        default: null
        type: str

   ldap_uri  LDAP URI. If `ldap://' is specified, STARTTLS is
             initiated by default.
             Can not be used with the `ipa_host' option.
        default: null
        type: str

   password  Use this password for the key instead of one randomly
             generated.
        default: null
        type: str

   [1mpath[0m    The base path where to put generated keytab file.
        aliases: [keytab]
        type: path

   [1mprincipal[0m  The non-realm part of the full principal name.
        type: str

   retrieve_mode  Retrieve an existing key from the server instead of
                  generating a new one.
                  This is incompatible with the `password', and will
                  work only against a IPA server more recent than
                  version 3.3.
                  The user requesting the keytab must have access to
                  the keys for this operation to succeed.
                  Be aware that if set `true', a new keytab will be
                  generated.
                  This invalidates all previously retrieved keytabs
                  for this service principal.
        default: null
        type: bool

   sasl_mech  SASL mechanism to use if `bind_dn' and `bind_pw' are not
              specified.
        choices: [GSSAPI, EXTERNAL]
        default: null
        type: str

   state   The state of the keytab file.
           `present' only check for existence of a file, if you want
           to recreate keytab with other parameters you should set
           `force=true'.
        choices: [present, absent]
        default: present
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

[1mREQUIREMENTS:[0m  freeipa-client, Managed host is FreeIPA client


[1mAUTHOR[0m: Alexander Bakanovskii (@abakanovskii)

[1mEXAMPLES:[0m
- name: Get Kerberos ticket using default principal
  community.general.krb_ticket:
    password: "{{ aldpro_admin_password }}"

- name: Create keytab
  community.general.ipa_getkeytab:
    path: /etc/ipa/test.keytab
    principal: HTTP/freeipa-dc02.ipa.test
    ipa_host: freeipa-dc01.ipa.test

- name: Retrieve already existing keytab
  community.general.ipa_getkeytab:
    path: /etc/ipa/test.keytab
    principal: HTTP/freeipa-dc02.ipa.test
    ipa_host: freeipa-dc01.ipa.test
    retrieve_mode: true

- name: Force keytab recreation
  community.general.ipa_getkeytab:
    path: /etc/ipa/test.keytab
    principal: HTTP/freeipa-dc02.ipa.test
    ipa_host: freeipa-dc01.ipa.test
    force: true

