> MODULE [1mcommunity.general.ipa_otptoken[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_otptoken.py)

  Add, modify, and delete One Time Passwords in IPA.

[1mOPTIONS[0m (red indicates it is required):

   algorithm  Token hash algorithm.
              [1mNote:[0m Cannot be modified after OTP is created.
        choices: [sha1, sha256, sha384, sha512]
        default: null
        type: str

   counter  Initial counter for the HOTP token.
            [1mNote:[0m Cannot be modified after OTP is created.
        default: null
        type: int

   description  Description of the token (informational only).
        default: null
        type: str

   digits  Number of digits each token code will have.
           [1mNote:[0m Cannot be modified after OTP is created.
        choices: [6, 8]
        default: null
        type: int

   enabled  Mark the token as enabled (default `true').
        default: true
        type: bool

   interval  Length of TOTP token code validity in seconds.
             [1mNote:[0m Cannot be modified after OTP is created.
        default: null
        type: int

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

   model   Token model (informational only).
        default: null
        type: str

   newuniqueid  If specified, the unique ID specified will be changed
                to this.
        default: null
        type: str

   notafter  Last date/time the token can be used.
             In the format `YYYYMMddHHmmss'.
             For example, `20200121182022' will allow the token to be
             used until 21 January 2020 at 18:20:22.
        default: null
        type: str

   notbefore  First date/time the token can be used.
              In the format `YYYYMMddHHmmss'.
              For example, `20180121182022' will allow the token to be
              used starting on 21 January 2018 at 18:20:22.
        default: null
        type: str

   offset  TOTP token / IPA server time difference.
           [1mNote:[0m Cannot be modified after OTP is created.
        default: null
        type: int

   otptype  Type of OTP.
            [1mNote:[0m Cannot be modified after OTP is created.
        choices: [totp, hotp]
        default: null
        type: str

   owner   Assigned user of the token.
        default: null
        type: str

   secretkey  Token secret (Base64).
              If OTP is created and this is not specified, a random
              secret will be generated by IPA.
              [1mNote:[0m Cannot be modified after OTP is created.
        default: null
        type: str

   serial  Token serial (informational only).
        default: null
        type: str

   state   State to ensure.
        choices: [present, absent]
        default: present
        type: str

   [1muniqueid[0m  Unique ID of the token in IPA.
        aliases: [name]
        type: str

   validate_certs  This only applies if `ipa_prot' is `https'.
                   If set to `false', the SSL certificates will not be
                   validated.
                   This should only set to `false' used on personally
                   controlled sites using self-signed certificates.
        default: true
        type: bool

   vendor  Token vendor name (informational only).
        default: null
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

[1mAUTHOR[0m: justchris1 (@justchris1)

[1mEXAMPLES:[0m
- name: Create a totp for pinky, allowing the IPA server to generate using defaults
  community.general.ipa_otptoken:
    uniqueid: Token123
    otptype: totp
    owner: pinky
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Create a 8 digit hotp for pinky with sha256 with specified validity times
  community.general.ipa_otptoken:
    uniqueid: Token123
    enabled: true
    otptype: hotp
    digits: 8
    secretkey: UMKSIER00zT2T2tWMUlTRmNlekRCbFQvWFBVZUh2dElHWGR6T3VUR3IzK2xjaFk9
    algorithm: sha256
    notbefore: 20180121182123
    notafter: 20220121182123
    owner: pinky
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Update Token123 to indicate a vendor, model, serial number (info only), and description
  community.general.ipa_otptoken:
    uniqueid: Token123
    vendor: Acme
    model: acme101
    serial: SerialNumber1
    description: Acme OTP device
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Disable Token123
  community.general.ipa_otptoken:
    uniqueid: Token123
    enabled: false
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Rename Token123 to TokenABC and enable it
  community.general.ipa_otptoken:
    uniqueid: Token123
    newuniqueid: TokenABC
    enabled: true
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

[1mRETURN VALUES:[0m

   otptoken  OTP Token as returned by IPA API.
        returned: always
        type: dict

