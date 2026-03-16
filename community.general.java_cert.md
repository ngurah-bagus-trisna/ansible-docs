> MODULE [1mcommunity.general.java_cert[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/java_cert.py)

  This is a wrapper module around keytool, which can be used to import
  certificates and optionally private keys to a given java keystore,
  or remove them from it.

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

   cert_alias  Imported certificate alias.
               The alias is used when checking for the presence of a
               certificate in the keystore.
        default: null
        type: str

   cert_content  Content of the certificate used to create the
                 keystore.
                 Exactly one of `cert_url', `cert_path',
                 `cert_content', or `pkcs12_path' is required to load
                 certificate.
        default: null
        type: str

   cert_path  Local path to load certificate from.
              Exactly one of `cert_url', `cert_path', `cert_content',
              or `pkcs12_path' is required to load certificate.
        default: null
        type: path

   cert_port  Port to connect to URL.
              This will be used to create server URL:PORT.
        default: 443
        type: int

   cert_url  Basic URL to fetch SSL certificate from.
             Exactly one of `cert_url', `cert_path', `cert_content',
             or `pkcs12_path' is required to load certificate.
        default: null
        type: str

   executable  Path to keytool binary if not used we search in PATH
               for it.
        default: keytool
        type: str

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   keystore_create  Create keystore if it does not exist.
        default: false
        type: bool

   [1mkeystore_pass[0m  Keystore password.
        type: str

   keystore_path  Path to keystore.
        default: null
        type: path

   keystore_type  Keystore type (JCEKS, JKS).
        default: null
        type: str

   mode    The permissions the resulting filesystem object should
           have.
           For those used to `/usr/bin/chmod' remember that modes are
           actually octal numbers. You must give Ansible enough
           information to parse them correctly. For consistent
           results, quote octal numbers (for example, `'644'' or
           `'1777'') so Ansible receives a string and can do its own
           conversion from string into number. Adding a leading zero
           (for example, `0755') works sometimes, but can fail in
           loops and some other circumstances.
           Giving Ansible a number without following either of these
           rules will end up with a decimal number which will have
           unexpected results.
           As of Ansible 1.8, the mode may be specified as a symbolic
           mode (for example, `u+rwx' or `u=rw,g=r,o=r').
           If `mode' is not specified and the destination filesystem
           object [1mdoes not[0m exist, the default `umask' on the
           system will be used when setting the mode for the newly
           created filesystem object.
           If `mode' is not specified and the destination filesystem
           object [1mdoes[0m exist, the mode of the existing
           filesystem object will be used.
           Specifying `mode' is the best way to ensure filesystem
           objects are created with the correct permissions. See
           CVE-2020-1736 for further details.
        default: null
        type: raw

   owner   Name of the user that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current user unless you
           are root, in which case it can preserve the previous
           ownership.
           Specifying a numeric username will be assumed to be a user
           ID and not a username. Avoid numeric usernames to avoid
           this confusion.
        default: null
        type: str

   pkcs12_alias  Alias in the PKCS12 keystore.
        default: null
        type: str

   pkcs12_password  Password for importing from PKCS12 keystore.
        default: null
        type: str

   pkcs12_path  Local path to load PKCS12 keystore from.
                Unlike `cert_url', `cert_path' and `cert_content', the
                PKCS12 keystore embeds the private key matching the
                certificate, and is used to import both the
                certificate and its private key into the java
                keystore.
                Exactly one of `cert_url', `cert_path',
                `cert_content', or `pkcs12_path' is required to load
                certificate.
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

   state   Defines action which can be either certificate import or
           removal.
           When state is present, the certificate will always
           idempotently be inserted into the keystore, even if there
           already exists a cert alias that is different.
        choices: [absent, present]
        default: present
        type: str

   trust_cacert  Trust imported cert as CAcert.
        default: false
        type: bool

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
        support: full

[1mREQUIREMENTS:[0m  openssl, keytool


[1mAUTHOR[0m: Adam Hamsik (@haad)

[1mEXAMPLES:[0m
- name: Import SSL certificate from google.com to a given cacerts keystore
  community.general.java_cert:
    cert_url: google.com
    cert_port: 443
    keystore_path: /usr/lib/jvm/jre7/lib/security/cacerts
    keystore_pass: changeit
    state: present

- name: Remove certificate with given alias from a keystore
  community.general.java_cert:
    cert_url: google.com
    keystore_path: /usr/lib/jvm/jre7/lib/security/cacerts
    keystore_pass: changeit
    executable: /usr/lib/jvm/jre7/bin/keytool
    state: absent

- name: Import trusted CA from SSL certificate
  community.general.java_cert:
    cert_path: /opt/certs/rootca.crt
    keystore_path: /tmp/cacerts
    keystore_pass: changeit
    keystore_create: true
    state: present
    cert_alias: LE_RootCA
    trust_cacert: true

- name: Import trusted CA from the SSL certificate stored in the cert_content variable
  community.general.java_cert:
    cert_content: |
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----
    keystore_path: /tmp/cacerts
    keystore_pass: changeit
    keystore_create: true
    state: present
    cert_alias: LE_RootCA
    trust_cacert: true

- name: Import SSL certificate from google.com to a keystore, create it if it doesn't exist
  community.general.java_cert:
    cert_url: google.com
    keystore_path: /tmp/cacerts
    keystore_pass: changeit
    keystore_create: true
    state: present

- name: Import a pkcs12 keystore with a specified alias, create it if it doesn't exist
  community.general.java_cert:
    pkcs12_path: "/tmp/importkeystore.p12"
    cert_alias: default
    keystore_path: /opt/wildfly/standalone/configuration/defaultkeystore.jks
    keystore_pass: changeit
    keystore_create: true
    state: present

- name: Import SSL certificate to JCEKS keystore
  community.general.java_cert:
    pkcs12_path: "/tmp/importkeystore.p12"
    pkcs12_alias: default
    pkcs12_password: somepass
    cert_alias: default
    keystore_path: /opt/someapp/security/keystore.jceks
    keystore_type: "JCEKS"
    keystore_pass: changeit
    keystore_create: true
    state: present

[1mRETURN VALUES:[0m

   cmd     Executed command to get action done.
        returned: success
        sample: keytool -importcert -noprompt -keystore
        type: str

   msg     Output from stdout of keytool command after execution of
           given command.
        returned: success
        sample: Module require existing keystore at keystore_path '/tmp/test/cacerts'
        type: str

   rc      Keytool command execution return value.
        returned: success
        sample: '0'
        type: int

