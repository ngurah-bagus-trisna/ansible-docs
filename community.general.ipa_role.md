> MODULE [1mcommunity.general.ipa_role[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_role.py)

  Add, modify and delete a role within FreeIPA server using FreeIPA
  API.

[1mOPTIONS[0m (red indicates it is required):

   [1mcn[0m      Role name.
           Can not be changed as it is the unique identifier.
        aliases: [name]
        type: str

   description  A description of this role-group.
        default: null
        type: str

   group   List of group names assign to this role.
           If an empty list is passed all assigned groups will be
           unassigned from the role.
           If option is omitted groups will not be checked or changed.
           If option is passed all assigned groups that are not passed
           will be unassigned from the role.
        default: null
        elements: str
        type: list

   host    List of host names to assign.
           If an empty list is passed all assigned hosts will be
           unassigned from the role.
           If option is omitted hosts will not be checked or changed.
           If option is passed all assigned hosts that are not passed
           will be unassigned from the role.
        default: null
        elements: str
        type: list

   hostgroup  List of host group names to assign.
              If an empty list is passed all assigned host groups will
              be removed from the role.
              If option is omitted host groups will not be checked or
              changed.
              If option is passed all assigned hostgroups that are not
              passed will be unassigned from the role.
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

   privilege  List of privileges granted to the role.
              If an empty list is passed all assigned privileges will
              be removed.
              If option is omitted privileges will not be checked or
              changed.
              If option is passed all assigned privileges that are not
              passed will be removed.
        default: null
        elements: str
        type: list

   service  List of service names to assign.
            If an empty list is passed all assigned services will be
            removed from the role.
            If option is omitted services will not be checked or
            changed.
            If option is passed all assigned services that are not
            passed will be removed from the role.
        default: null
        elements: str
        type: list

   state   State to ensure.
        choices: [absent, present]
        default: present
        type: str

   user    List of user names to assign.
           If an empty list is passed all assigned users will be
           removed from the role.
           If option is omitted users will not be checked or changed.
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
- name: Ensure role is present
  community.general.ipa_role:
    name: dba
    description: Database Administrators
    state: present
    user:
      - pinky
      - brain
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure role with certain details
  community.general.ipa_role:
    name: another-role
    description: Just another role
    group:
      - editors
    host:
      - host01.example.com
    hostgroup:
      - hostgroup01
    privilege:
      - Group Administrators
      - User Administrators
    service:
      - service01

- name: Ensure role is absent
  community.general.ipa_role:
    name: dba
    state: absent
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

[1mRETURN VALUES:[0m

   role    Role as returned by IPA API.
        returned: always
        type: dict

