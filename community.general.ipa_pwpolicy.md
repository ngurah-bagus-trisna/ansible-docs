> MODULE [1mcommunity.general.ipa_pwpolicy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_pwpolicy.py)

  Add, modify, or delete a password policy using the IPA API.

[1mOPTIONS[0m (red indicates it is required):

   dictcheck  Check whether the password (with possible modifications)
              matches a word in a dictionary (using cracklib).
        default: null
        type: bool

   failinterval  Period (in seconds) after which the number of failed
                 login attempts is reset.
        default: null
        type: str

   gracelimit  Maximum number of LDAP logins after password
               expiration.
        default: null
        type: int

   group   Name of the group that the policy applies to.
           If omitted, the global policy is used.
        aliases: [name]
        default: null
        type: str

   historylength  Number of previous passwords that are remembered.
                  Users cannot reuse remembered passwords.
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

   lockouttime  Period (in seconds) for which users are locked out.
        default: null
        type: str

   maxfailcount  Maximum number of consecutive failures before
                 lockout.
        default: null
        type: str

   maxpwdlife  Maximum password lifetime (in days).
        default: null
        type: str

   maxrepeat  Maximum number of allowed same consecutive characters in
              the new password.
        default: null
        type: int

   maxsequence  Maximum length of monotonic character sequences in the
                new password. An example of a monotonic sequence of
                length 5 is `12345'.
        default: null
        type: int

   minclasses  Minimum number of character classes.
        default: null
        type: str

   minlength  Minimum password length.
        default: null
        type: str

   minpwdlife  Minimum password lifetime (in hours).
        default: null
        type: str

   priority  Priority of the policy.
             High number means lower priority.
             Required when `cn' is not the global policy.
        default: null
        type: str

   state   State to ensure.
        choices: [absent, present]
        default: present
        type: str

   usercheck  Check whether the password (with possible modifications)
              contains the user name in some form (if the name has > 3
              characters).
        default: null
        type: bool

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

[1mAUTHOR[0m: Adralioh (@adralioh)

[1mEXAMPLES:[0m
- name: Modify the global password policy
  community.general.ipa_pwpolicy:
    maxpwdlife: '90'
    minpwdlife: '1'
    historylength: '8'
    minclasses: '3'
    minlength: '16'
    maxfailcount: '6'
    failinterval: '60'
    lockouttime: '600'
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure the password policy for the group admins is present
  community.general.ipa_pwpolicy:
    group: admins
    state: present
    maxpwdlife: '60'
    minpwdlife: '24'
    historylength: '16'
    minclasses: '4'
    priority: '10'
    minlength: '6'
    maxfailcount: '4'
    failinterval: '600'
    lockouttime: '1200'
    gracelimit: 3
    maxrepeat: 3
    maxsequence: 3
    dictcheck: true
    usercheck: true
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure that the group sysops does not have a unique password policy
  community.general.ipa_pwpolicy:
    group: sysops
    state: absent
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

[1mRETURN VALUES:[0m

   pwpolicy  Password policy as returned by IPA API.
        returned: always
        sample:
          cn:
          - admins
          cospriority:
          - '10'
          dn: cn=admins,cn=EXAMPLE.COM,cn=kerberos,dc=example,dc=com
          krbmaxpwdlife:
          - '60'
          krbminpwdlife:
          - '24'
          krbpwdfailurecountinterval:
          - '600'
          krbpwdhistorylength:
          - '16'
          krbpwdlockoutduration:
          - '1200'
          krbpwdmaxfailure:
          - '4'
          krbpwdmindiffchars:
          - '4'
          objectclass:
          - top
          - nscontainer
          - krbpwdpolicy
        type: dict

