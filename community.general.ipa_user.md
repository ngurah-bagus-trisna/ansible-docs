> MODULE [1mcommunity.general.ipa_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_user.py)

  Add, modify and delete user within IPA server.

[1mOPTIONS[0m (red indicates it is required):

   displayname  Display name.
        default: null
        type: str

   gidnumber  Posix Group ID.
        default: null
        type: str

   givenname  First name.
              If user does not exist and `state=present', the usage of
              `givenname' is required.
        default: null
        type: str

   homedirectory  Default home directory of the user.
        default: null
        type: str

   ipa_host  IP or hostname of IPA server.
             If the value is not specified in the task, the value of
             environment variable `IPA_HOST' will be used instead.
             If both the environment variable `IPA_HOST' and the value
             are not specified in the task, then DNS will be used to
             try to discover the FreeIPA server.
             The relevant entry needed in FreeIPA is the `ipa-ca'
             entry.
             If neither the DNS entry, nor the environment `IPA_HOST',
             nor the value are available in the task, then the default
             value will be used.
        default: ipa.example.com
        type: str

   ipa_pass  Password of administrative user.
             If the value is not specified in the task, the value of
             environment variable `IPA_PASS' will be used instead.
             Note that if the `urllib_gssapi' library is available, it
             is possible to use GSSAPI to authenticate to FreeIPA.
             If the environment variable `KRB5CCNAME' is available,
             the module will use this kerberos credentials cache to
             authenticate to the FreeIPA server.
             If the environment variable `KRB5_CLIENT_KTNAME' is
             available, and `KRB5CCNAME' is not; the module will use
             this kerberos keytab to authenticate.
             If GSSAPI is not available, the usage of `ipa_pass' is
             required.
        default: null
        type: str

   ipa_port  Port of FreeIPA / IPA server.
             If the value is not specified in the task, the value of
             environment variable `IPA_PORT' will be used instead.
             If both the environment variable `IPA_PORT' and the value
             are not specified in the task, then default value is set.
        default: 443
        type: int

   ipa_prot  Protocol used by IPA server.
             If the value is not specified in the task, the value of
             environment variable `IPA_PROT' will be used instead.
             If both the environment variable `IPA_PROT' and the value
             are not specified in the task, then default value is set.
        choices: [http, https]
        default: https
        type: str

   ipa_timeout  Specifies idle timeout (in seconds) for the
                connection.
                For bulk operations, you may want to increase this in
                order to avoid timeout from IPA server.
                If the value is not specified in the task, the value
                of environment variable `IPA_TIMEOUT' will be used
                instead.
                If both the environment variable `IPA_TIMEOUT' and the
                value are not specified in the task, then default
                value is set.
        default: 10
        type: int

   ipa_user  Administrative account used on IPA server.
             If the value is not specified in the task, the value of
             environment variable `IPA_USER' will be used instead.
             If both the environment variable `IPA_USER' and the value
             are not specified in the task, then default value is set.
        default: admin
        type: str

   krbpasswordexpiration  Date at which the user password will expire.
                          In the format YYYYMMddHHmmss.
                          For example `20180121182022' will expire on
                          21 January 2018 at 18:20:22.
        default: null
        type: str

   loginshell  Login shell.
        default: null
        type: str

   mail    List of mail addresses assigned to the user.
           If an empty list is passed all assigned email addresses
           will be deleted.
           If None is passed email addresses will not be checked or
           changed.
        default: null
        elements: str
        type: list

   password  Password for a user.
             Will not be set for an existing user unless
             `update_password=always', which is the default.
        default: null
        type: str

   sn      Surname.
           If user does not exist and `state=present', the usage of
           `sn' is required.
        default: null
        type: str

   sshpubkey  List of public SSH key.
              If an empty list is passed all assigned public keys will
              be deleted.
              If None is passed SSH public keys will not be checked or
              changed.
        default: null
        elements: str
        type: list

   state   State to ensure.
        choices: [absent, disabled, enabled, present]
        default: present
        type: str

   telephonenumber  List of telephone numbers assigned to the user.
                    If an empty list is passed all assigned telephone
                    numbers will be deleted.
                    If None is passed telephone numbers will not be
                    checked or changed.
        default: null
        elements: str
        type: list

   title   Title.
        default: null
        type: str

   [1muid[0m     Uid of the user.
        aliases: [name]
        type: str

   uidnumber  Account Settings UID/Posix User ID number.
        default: null
        type: str

   update_password  Set password for a user.
        choices: [always, on_create]
        default: always
        type: str

   userauthtype  The authentication type to use for the user.
                 To remove all authentication types from the user, use
                 an empty list `[]'.
                 The choice `idp' and `passkey' has been added in
                 community.general 8.1.0.
        choices: [password, radius, otp, pkinit, hardened, idp, passkey]
        default: null
        elements: str
        type: list

   validate_certs  This only applies if `ipa_prot' is `https'.
                   If set to `false', the SSL certificates will not be
                   validated.
                   This should only set to `false' used on personally
                   controlled sites using self-signed certificates.
        default: true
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

[1mREQUIREMENTS:[0m  base64, hashlib


[1mAUTHOR[0m: Thomas Krahn (@Nosmoht)

[1mEXAMPLES:[0m
- name: Ensure pinky is present and always reset password
  community.general.ipa_user:
    name: pinky
    state: present
    krbpasswordexpiration: 20200119235959
    givenname: Pinky
    sn: Acme
    mail:
      - pinky@acme.com
    telephonenumber:
      - '+555123456'
    sshpubkey:
      - ssh-rsa ....
      - ssh-dsa ....
    uidnumber: '1001'
    gidnumber: '100'
    homedirectory: /home/pinky
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure brain is absent
  community.general.ipa_user:
    name: brain
    state: absent
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure pinky is present but don't reset password if already exists
  community.general.ipa_user:
    name: pinky
    state: present
    givenname: Pinky
    sn: Acme
    password: zounds
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret
    update_password: on_create

- name: Ensure pinky is present and using one time password and RADIUS authentication
  community.general.ipa_user:
    name: pinky
    state: present
    userauthtype:
      - otp
      - radius
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

[1mRETURN VALUES:[0m

   user    User as returned by IPA API.
        returned: always
        type: dict

