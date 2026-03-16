> MODULE [1mcommunity.general.ipa_hbacrule[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_hbacrule.py)

  Add, modify or delete an IPA HBAC rule using IPA API.

[1mOPTIONS[0m (red indicates it is required):

   [1mcn[0m      Canonical name.
           Can not be changed as it is the unique identifier.
        aliases: [name]
        type: str

   description  Description.
        default: null
        type: str

   host    List of host names to assign.
           If an empty list is passed all hosts will be removed from
           the rule.
           If option is omitted hosts will not be checked or changed.
        default: null
        elements: str
        type: list

   hostcategory  Host category.
        choices: [all]
        default: null
        type: str

   hostgroup  List of hostgroup names to assign.
              If an empty list is passed all hostgroups will be
              removed from the rule.
              If option is omitted hostgroups will not be checked or
              changed.
        default: null
        elements: str
        type: list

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

   service  List of service names to assign.
            If an empty list is passed all services will be removed
            from the rule.
            If option is omitted services will not be checked or
            changed.
        default: null
        elements: str
        type: list

   servicecategory  Service category.
        choices: [all]
        default: null
        type: str

   servicegroup  List of service group names to assign.
                 If an empty list is passed all assigned service
                 groups will be removed from the rule.
                 If option is omitted service groups will not be
                 checked or changed.
        default: null
        elements: str
        type: list

   sourcehost  List of source host names to assign.
               If an empty list if passed all assigned source hosts
               will be removed from the rule.
               If option is omitted source hosts will not be checked
               or changed.
        default: null
        elements: str
        type: list

   sourcehostcategory  Source host category.
        choices: [all]
        default: null
        type: str

   sourcehostgroup  List of source host group names to assign.
                    If an empty list if passed all assigned source
                    host groups will be removed from the rule.
                    If option is omitted source host groups will not
                    be checked or changed.
        default: null
        elements: str
        type: list

   state   State to ensure.
        choices: [absent, disabled, enabled, present]
        default: present
        type: str

   user    List of user names to assign.
           If an empty list if passed all assigned users will be
           removed from the rule.
           If option is omitted users will not be checked or changed.
        default: null
        elements: str
        type: list

   usercategory  User category.
        choices: [all]
        default: null
        type: str

   usergroup  List of user group names to assign.
              If an empty list if passed all assigned user groups will
              be removed from the rule.
              If option is omitted user groups will not be checked or
              changed.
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

[1mAUTHOR[0m: Thomas Krahn (@Nosmoht)

[1mEXAMPLES:[0m
- name: Ensure rule to allow all users to access any host from any host
  community.general.ipa_hbacrule:
    name: allow_all
    description: Allow all users to access any host from any host
    hostcategory: all
    servicecategory: all
    usercategory: all
    state: present
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure rule with certain limitations
  community.general.ipa_hbacrule:
    name: allow_all_developers_access_to_db
    description: Allow all developers to access any database from any host
    hostgroup:
      - db-server
    usergroup:
      - developers
    state: present
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure rule is absent
  community.general.ipa_hbacrule:
    name: rule_to_be_deleted
    state: absent
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

[1mRETURN VALUES:[0m

   hbacrule  HBAC rule as returned by IPA API.
        returned: always
        type: dict

