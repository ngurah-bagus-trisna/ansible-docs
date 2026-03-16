> MODULE [1mcommunity.general.java_keystore[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/java_keystore.py)

  Bundle a x509 certificate and its private key into a Java Keystore
  in JKS format.

[1mOPTIONS[0m (red indicates it is required):

   attributes  The attributes the resulting filesystem object should
               have.
               To get supported flags look at the man page for
               `chattr' on the target system.
               This string should contain the attributes in the same
               order as the one displayed by `lsattr'.
               The `=' operator is assumed as default, otherwise `+'
               or `-' operators need to be included in the string.
        aliases: [attr]
        default: null
        type: str

   certificate  Content of the certificate used to create the
                keystore.
                If the fingerprint of the provided certificate does
                not match the fingerprint of the certificate bundled
                in the keystore, the keystore is regenerated with the
                provided certificate.
                Exactly one of `certificate' or `certificate_path' is
                required.
        default: null
        type: str

   certificate_path  Location of the certificate used to create the
                     keystore.
                     If the fingerprint of the provided certificate
                     does not match the fingerprint of the certificate
                     bundled in the keystore, the keystore is
                     regenerated with the provided certificate.
                     Exactly one of `certificate' or
                     `certificate_path' is required.
        default: null
        type: path

   [1mdest[0m    Absolute path of the generated keystore.
        type: path

   force   Keystore is created even if it already exists.
        default: false
        type: bool

   group   Name of the group that should own jks file.
        default: null
        type: str

   keystore_type  Type of the Java keystore.
                  When this option is omitted and the keystore does
                  not already exist, the behavior follows `keytool''s
                  default store type which depends on Java version;
                  `pkcs12' since Java 9 and `jks' prior (may also be
                  `pkcs12' if new default has been backported to this
                  version).
                  When this option is omitted and the keystore already
                  exists, the current type is left untouched, unless
                  another option leads to overwrite the keystore (in
                  that case, this option behaves like for keystore
                  creation).
                  When `keystore_type' is set, the keystore is created
                  with this type if it does not already exist, or is
                  overwritten to match the given type in case of
                  mismatch.
        choices: [jks, pkcs12]
        default: null
        type: str

   mode    Mode the file should be.
        default: null
        type: raw

   [1mname[0m    Name of the certificate in the keystore.
           If the provided name does not exist in the keystore, the
           module will re-create the keystore. This behavior changed
           in community.general 3.0.0, before that the module would
           fail when the name did not match.
        type: str

   owner   Name of the user that should own jks file.
        default: null
        type: str

   [1mpassword[0m  Password that should be used to secure the keystore.
             If the provided password fails to unlock the keystore,
             the module will re-create the keystore with the new
             passphrase. This behavior changed in community.general
             3.0.0, before that the module would fail when the
             password did not match.
        type: str

   private_key  Content of the private key used to create the
                keystore.
                Exactly one of `private_key' or `private_key_path' is
                required.
        default: null
        type: str

   private_key_passphrase  Passphrase used to read the private key, if
                           required.
        default: null
        type: str

   private_key_path  Location of the private key used to create the
                     keystore.
                     Exactly one of `private_key' or
                     `private_key_path' is required.
        default: null
        type: path

   selevel  The level part of the SELinux filesystem object context.
            This is the MLS/MCS attribute, sometimes known as the
            `range'.
            When set to `_default', it will use the `level' portion of
            the policy if available.
        default: null
        type: str

   serole  The role part of the SELinux filesystem object context.
           When set to `_default', it will use the `role' portion of
           the policy if available.
        default: null
        type: str

   setype  The type part of the SELinux filesystem object context.
           When set to `_default', it will use the `type' portion of
           the policy if available.
        default: null
        type: str

   seuser  The user part of the SELinux filesystem object context.
           By default it uses the `system' policy, where applicable.
           When set to `_default', it will use the `user' portion of
           the policy if available.
        default: null
        type: str

   ssl_backend  Backend for loading private keys and certificates.
        choices: [openssl, cryptography]
        default: openssl
        type: str

   unsafe_writes  Influence when to use atomic operation to prevent
                  data corruption or inconsistent reads from the
                  target filesystem object.
                  By default this module uses atomic operations to
                  prevent data corruption or inconsistent reads from
                  the target filesystem objects, but sometimes systems
                  are configured or just broken in ways that prevent
                  this. One example is docker mounted filesystem
                  objects, which cannot be updated atomically from
                  inside the container and can only be written in an
                  unsafe manner.
                  This option allows Ansible to fall back to unsafe
                  methods of updating filesystem objects when atomic
                  operations fail (however, it doesn't force Ansible
                  to perform unsafe writes).
                  IMPORTANT! Unsafe writes are subject to race
                  conditions and can lead to data corruption.
        default: false
        type: bool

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
      * `certificate' and `private_key' require that their
        contents are available on the controller (either inline
        in a playbook, or with the [ansible.builtin.file]
        lookup), while `certificate_path' and `private_key_path'
        require that the files are available on the target host.
      * By design, any change of a value of options
        `keystore_type', `name' or `password', as well as
        changes of key or certificate materials will cause the
        existing `dest' to be overwritten.

[1mSEE ALSO:[0m
      * Module community.crypto.openssl_pkcs12
      * Module community.general.java_cert

[1mREQUIREMENTS:[0m  openssl in PATH (when `ssl_backend=openssl'),
        keytool in PATH, cryptography >= 3.0 (when
        `ssl_backend=cryptography')


[1mAUTHOR[0m: Guillaume Grossetie (@Mogztter), quidame (@quidame)

[1mEXAMPLES:[0m
- name: Create a keystore for the given certificate/private key pair (inline)
  community.general.java_keystore:
    name: example
    certificate: |
      -----BEGIN CERTIFICATE-----
      h19dUZ2co2f...
      -----END CERTIFICATE-----
    private_key: |
      -----BEGIN RSA PRIVATE KEY-----
      DBVFTEVDVFJ...
      -----END RSA PRIVATE KEY-----
    password: changeit
    dest: /etc/security/keystore.jks

- name: Create a keystore for the given certificate/private key pair (with files on controller)
  community.general.java_keystore:
    name: example
    certificate: "{{ lookup('file', '/path/to/certificate.crt') }}"
    private_key: "{{ lookup('file', '/path/to/private.key') }}"
    password: changeit
    dest: /etc/security/keystore.jks

- name: Create a keystore for the given certificate/private key pair (with files on target host)
  community.general.java_keystore:
    name: snakeoil
    certificate_path: /etc/ssl/certs/ssl-cert-snakeoil.pem
    private_key_path: /etc/ssl/private/ssl-cert-snakeoil.key
    password: changeit
    dest: /etc/security/keystore.jks

[1mRETURN VALUES:[0m

   cmd     Executed command to get action done.
        returned: changed and failure
        sample: /usr/bin/openssl x509 -noout -in /tmp/user/1000/tmp8jd_lh23 -fingerprint -sha256
        type: str

   err     Output from stderr of keytool/openssl command after error
           of given command.
        returned: failure
        sample: 'Keystore password is too short - must be at least 6 characters
        
          '
        type: str

   msg     Output from stdout of keytool/openssl command after
           execution of given command or an error.
        returned: changed and failure
        sample: Unable to find the current certificate fingerprint in ...
        type: str

   rc      Keytool/openssl command execution return value.
        returned: changed and failure
        sample: '0'
        type: int

