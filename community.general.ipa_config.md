> MODULE [1mcommunity.general.ipa_config[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_config.py)

  Modify global configuration settings of a FreeIPA Server.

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

   ipaconfigstring  Extra hashes to generate in password plug-in.
        aliases: [configstring]
        choices: [AllowNThash, 'KDC:Disable Last Success', 'KDC:Disable Lockout', 'KDC:Disable Default
            Preauth for SPNs']
        default: null
        elements: str
        type: list

   ipadefaultemaildomain  Default e-mail domain for new users.
        aliases: [emaildomain]
        default: null
        type: str

   ipadefaultloginshell  Default shell for new users.
        aliases: [loginshell]
        default: null
        type: str

   ipadefaultprimarygroup  Default group for new users.
        aliases: [primarygroup]
        default: null
        type: str

   ipagroupobjectclasses  A list of group objectclasses.
        aliases: [groupobjectclasses]
        default: null
        elements: str
        type: list

   ipagroupsearchfields  A list of fields to search in when searching
                         for groups.
        aliases: [groupsearchfields]
        default: null
        elements: str
        type: list

   ipahomesrootdir  Default location of home directories.
        aliases: [homesrootdir]
        default: null
        type: str

   ipakrbauthzdata  Default types of PAC supported for services.
        aliases: [krbauthzdata]
        choices: [MS-PAC, PAD, 'nfs:NONE']
        default: null
        elements: str
        type: list

   ipamaxusernamelength  Maximum length of usernames.
        aliases: [maxusernamelength]
        default: null
        type: int

   ipapwdexpadvnotify  Notice of impending password expiration, in
                       days.
        aliases: [pwdexpadvnotify]
        default: null
        type: int

   ipasearchrecordslimit  Maximum number of records to search (-1 or 0
                          is unlimited).
        aliases: [searchrecordslimit]
        default: null
        type: int

   ipasearchtimelimit  Maximum amount of time (seconds) for a search
                       (-1 or 0 is unlimited).
        aliases: [searchtimelimit]
        default: null
        type: int

   ipaselinuxusermaporder  The SELinux user map order (order in
                           increasing priority of SELinux users).
        aliases: [selinuxusermaporder]
        default: null
        elements: str
        type: list

   ipauserauthtype  The authentication type to use by default.
                    The choice `idp' has been added in
                    community.general 7.3.0.
                    The choice `passkey' has been added in
                    community.general 8.1.0.
        aliases: [userauthtype]
        choices: [password, radius, otp, pkinit, hardened, idp, passkey, disabled]
        default: null
        elements: str
        type: list

   ipauserobjectclasses  A list of user objectclasses.
        aliases: [userobjectclasses]
        default: null
        elements: str
        type: list

   ipausersearchfields  A list of fields to search in when searching
                        for users.
        aliases: [usersearchfields]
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

[1mAUTHOR[0m: Fran Fitzpatrick (@fxfitz)

[1mEXAMPLES:[0m
- name: Ensure password plugin features DC:Disable Last Success and KDC:Disable Lockout are enabled
  community.general.ipa_config:
    ipaconfigstring: ["KDC:Disable Last Success", "KDC:Disable Lockout"]
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the default login shell is bash
  community.general.ipa_config:
    ipadefaultloginshell: /bin/bash
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the default e-mail domain is ansible.com
  community.general.ipa_config:
    ipadefaultemaildomain: ansible.com
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the default primary group is set to ipausers
  community.general.ipa_config:
    ipadefaultprimarygroup: ipausers
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the group search fields are set to 'cn,description'
  community.general.ipa_config:
    ipagroupsearchfields: ['cn', 'description']
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the home directory location is set to /home
  community.general.ipa_config:
    ipahomesrootdir: /home
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the default types of PAC supported for services is set to MS-PAC and PAD
  community.general.ipa_config:
    ipakrbauthzdata: ["MS-PAC", "PAD"]
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the maximum user name length is set to 32
  community.general.ipa_config:
    ipamaxusernamelength: 32
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the password expiration notice is set to 4 days
  community.general.ipa_config:
    ipapwdexpadvnotify: 4
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the search record limit is set to 100
  community.general.ipa_config:
    ipasearchrecordslimit: 100
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the search time limit is set to 2 seconds
  community.general.ipa_config:
    ipasearchtimelimit: 2
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the default user auth type is password
  community.general.ipa_config:
    ipauserauthtype: ['password']
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the user search fields is set to 'uid,givenname,sn,ou,title'
  community.general.ipa_config:
    ipausersearchfields: ['uid', 'givenname', 'sn', 'ou', 'title']
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

- name: Ensure the SELinux user map order is set
  community.general.ipa_config:
    ipaselinuxusermaporder:
      - "guest_u:s0"
      - "xguest_u:s0"
      - "user_u:s0"
      - "staff_u:s0-s0:c0.c1023"
      - "unconfined_u:s0-s0:c0.c1023"
    ipa_host: localhost
    ipa_user: admin
    ipa_pass: supersecret

[1mRETURN VALUES:[0m

   config  Configuration as returned by IPA API.
        returned: always
        type: dict

