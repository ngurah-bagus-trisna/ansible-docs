> MODULE [1mcommunity.general.ipa_sudorule[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_sudorule.py)

  Add, modify or delete sudo rule within IPA server using IPA API.

[1mOPTIONS[0m (red indicates it is required):

   cmd     List of commands assigned to the rule.
           If an empty list is passed all commands will be removed
           from the rule.
           If option is omitted commands will not be checked or
           changed.
        default: null
        elements: str
        type: list

   cmdcategory  Command category the rule applies to.
        choices: [all]
        default: null
        type: str

   cmdgroup  List of command groups assigned to the rule.
             If an empty list is passed all command groups will be
             removed from the rule.
             If option is omitted command groups will not be checked
             or changed.
        default: null
        elements: str
        type: list

   [1mcn[0m      Canonical name.
           Can not be changed as it is the unique identifier.
        aliases: [name]
        type: str

   deny_cmd  List of denied commands assigned to the rule.
             If an empty list is passed all commands will be removed
             from the rule.
             If option is omitted commands will not be checked or
             changed.
        default: null
        elements: str
        type: list

   deny_cmdgroup  List of denied command groups assigned to the rule.
                  If an empty list is passed all command groups will
                  be removed from the rule.
                  If option is omitted command groups will not be
                  checked or changed.
        default: null
        elements: str
        type: list

   description  Description of the sudo rule.
        default: null
        type: str

   host    List of hosts assigned to the rule.
           If an empty list is passed all hosts will be removed from
           the rule.
           If option is omitted hosts will not be checked or changed.
           Option `hostcategory' must be omitted to assign hosts.
        default: null
        elements: str
        type: list

   hostcategory  Host category the rule applies to.
                 If `all' is passed one must omit `host' and
                 `hostgroup'.
                 Option `host' and `hostgroup' must be omitted to
                 assign `all'.
        choices: [all]
        default: null
        type: str

   hostgroup  List of host groups assigned to the rule.
              If an empty list is passed all host groups will be
              removed from the rule.
              If option is omitted host groups will not be checked or
              changed.
              Option `hostcategory' must be omitted to assign host
              groups.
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

   runasextusers  List of external RunAs users.
        default: null
        elements: str
        type: list

   runasgroupcategory  RunAs Group category the rule applies to.
        choices: [all]
        default: null
        type: str

   runasusercategory  RunAs User category the rule applies to.
        choices: [all]
        default: null
        type: str

   state   State to ensure.
        choices: [absent, disabled, enabled, present]
        default: present
        type: str

   sudoopt  List of options to add to the sudo rule.
        default: null
        elements: str
        type: list

   user    List of users assigned to the rule.
           If an empty list is passed all users will be removed from
           the rule.
           If option is omitted users will not be checked or changed.
        default: null
        elements: str
        type: list

   usercategory  User category the rule applies to.
        choices: [all]
        default: null
        type: str

   usergroup  List of user groups assigned to the rule.
              If an empty list is passed all user groups will be
              removed from the rule.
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
- name: Ensure sudo rule is present that's allows all every body to execute any command on any host without being asked
    for a password.
  community.general.ipa_sudorule:
    name: sudo_all_nopasswd
    cmdcategory: all
    description: Allow to run every command with sudo without password
    hostcategory: all
    sudoopt:
      - '!authenticate'
    usercategory: all
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure user group developers can run every command on host group db-server as well as on host db01.example.com.
  community.general.ipa_sudorule:
    name: sudo_dev_dbserver
    description: Allow developers to run every command with sudo on all database server
    cmdcategory: all
    host:
      - db01.example.com
    hostgroup:
      - db-server
    sudoopt:
      - '!authenticate'
    usergroup:
      - developers
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure user group operations can run any commands that is part of operations-cmdgroup on any host as user root.
  community.general.ipa_sudorule:
    name: sudo_operations_all
    description: Allow operators to run any commands that is part of operations-cmdgroup on any host as user root.
    cmdgroup:
      - operations-cmdgroup
    hostcategory: all
    runasextusers:
      - root
    sudoopt:
      - '!authenticate'
    usergroup:
      - operators
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

[1mRETURN VALUES:[0m

   sudorule  Sudorule as returned by IPA.
        returned: always
        type: dict

