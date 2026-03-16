> MODULE [1mcommunity.general.ipa_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_group.py)

  Add, modify and delete group within IPA server.

[1mOPTIONS[0m (red indicates it is required):

   append  If `true', add the listed `user' and `group' to the group
           members.
           If `false', only the listed `user' and `group' will be
           group members, removing any other members.
        default: false
        type: bool

   [1mcn[0m      Canonical name.
           Can not be changed as it is the unique identifier.
        aliases: [name]
        type: str

   description  Description of the group.
        default: null
        type: str

   external  Allow adding external non-IPA members from trusted
             domains.
        default: null
        type: bool

   external_user  List of external users assigned to this group.
                  Behaves identically to `user' with respect to
                  `append' attribute.
                  List entries can be in `DOMAIN\\username' or SID
                  format.
                  Unless SIDs are provided, the module will always
                  attempt to make changes even if the group already
                  has all the users. This is because only SIDs are
                  returned by IPA query.
                  `external=true' is needed for this option to work.
        default: null
        elements: str
        type: list

   gidnumber  GID (use this option to set it manually).
        aliases: [gid]
        default: null
        type: str

   group   List of group names assigned to this group.
           If `append=false' and an empty list is passed all groups
           will be removed from this group.
           Groups that are already assigned but not passed will be
           removed.
           If `append=true' the listed groups will be assigned without
           removing other groups.
           If option is omitted assigned groups will not be checked or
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

   nonposix  Create as a non-POSIX group.
        default: null
        type: bool

   state   State to ensure.
        choices: [absent, present]
        default: present
        type: str

   user    List of user names assigned to this group.
           If `append=false' and an empty list is passed all users
           will be removed from this group.
           Users that are already assigned but not passed will be
           removed.
           If `append=true' the listed users will be assigned without
           removing other users.
           If option is omitted assigned users will not be checked or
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
- name: Ensure group is present
  community.general.ipa_group:
    name: oinstall
    gidnumber: '54321'
    state: present
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure that groups sysops and appops are assigned to ops but no other group
  community.general.ipa_group:
    name: ops
    group:
      - sysops
      - appops
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure that users linus and larry are assign to the group, but no other user
  community.general.ipa_group:
    name: sysops
    user:
      - linus
      - larry
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure that new starter named john is member of the group, without removing other members
  community.general.ipa_group:
    name: developers
    user:
      - john
    append: true
    state: present
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Add external user to a group
  community.general.ipa_group:
    name: developers
    external: true
    append: true
    external_user:
      - S-1-5-21-123-1234-12345-63421
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Add a user from MYDOMAIN
  community.general.ipa_group:
    name: developers
    external: true
    append: true
    external_user:
      - MYDOMAIN\\john
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure group is absent
  community.general.ipa_group:
    name: sysops
    state: absent
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

[1mRETURN VALUES:[0m

   group   Group as returned by IPA API.
        returned: always
        type: dict

