> MODULE [1mcommunity.general.ipa_otpconfig[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_otpconfig.py)

  Modify global configuration settings of a FreeIPA Server with
  respect to OTP (One Time Passwords).

[1mOPTIONS[0m (red indicates it is required):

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

   ipatokenhotpauthwindow  HOTP authentication window in number of
                           hops.
        aliases: [hotpauthwindow]
        default: null
        type: int

   ipatokenhotpsyncwindow  HOTP synchronization window in hops.
        aliases: [hotpsyncwindow]
        default: null
        type: int

   ipatokentotpauthwindow  TOTP authentication window in seconds.
        aliases: [totpauthwindow]
        default: null
        type: int

   ipatokentotpsyncwindow  TOTP synchronization window in seconds.
        aliases: [totpsyncwindow]
        default: null
        type: int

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

[1mAUTHOR[0m: justchris1 (@justchris1)

[1mEXAMPLES:[0m
- name: Ensure the TOTP authentication window is set to 300 seconds
  community.general.ipa_otpconfig:
    ipatokentotpauthwindow: '300'
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the TOTP synchronization window is set to 86400 seconds
  community.general.ipa_otpconfig:
    ipatokentotpsyncwindow: '86400'
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the HOTP authentication window is set to 10 hops
  community.general.ipa_otpconfig:
    ipatokenhotpauthwindow: '10'
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the HOTP synchronization window is set to 100 hops
  community.general.ipa_otpconfig:
    ipatokenhotpsyncwindow: '100'
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

[1mRETURN VALUES:[0m

   otpconfig  OTP configuration as returned by IPA API.
        returned: always
        type: dict

