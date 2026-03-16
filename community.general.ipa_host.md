> MODULE [1mcommunity.general.ipa_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_host.py)

  Add, modify and delete an IPA host using IPA API.

[1mOPTIONS[0m (red indicates it is required):

   description  A description of this host.
        default: null
        type: str

   force   Force host name even if not in DNS.
        default: null
        type: bool

   force_creation  Create host if `state=disabled' or `state=enabled'
                   but not present.
        default: true
        type: bool

   [1mfqdn[0m    Full qualified domain name.
           Can not be changed as it is the unique identifier.
        aliases: [name]
        type: str

   ip_address  Add the host to DNS with this IP address.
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

   mac_address  List of Hardware MAC address(es) off this host.
                If option is omitted MAC addresses will not be checked
                or changed.
                If an empty list is passed all assigned MAC addresses
                will be removed.
                MAC addresses that are already assigned but not passed
                will be removed.
        aliases: [macaddress]
        default: null
        elements: str
        type: list

   ns_hardware_platform  Host hardware platform (for example `Lenovo
                         T61"').
        aliases: [nshardwareplatform]
        default: null
        type: str

   ns_host_location  Host location (for example `Lab 2').
        aliases: [nshostlocation]
        default: null
        type: str

   ns_os_version  Host operating system and version (for example
                  `Fedora 9').
        aliases: [nsosversion]
        default: null
        type: str

   random_password  Generate a random password to be used in bulk
                    enrollment.
        default: null
        type: bool

   state   State to ensure.
        choices: [absent, disabled, enabled, present]
        default: present
        type: str

   update_dns  If set `true' with `state=absent', then removes DNS
               records of the host managed by FreeIPA DNS.
               This option has no effect for states other than
               `absent'.
        default: null
        type: bool

   user_certificate  List of Base-64 encoded server certificates.
                     If option is omitted certificates will not be
                     checked or changed.
                     If an empty list is passed all assigned
                     certificates will be removed.
                     Certificates already assigned but not passed will
                     be removed.
        aliases: [usercertificate]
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
- name: Ensure host is present
  community.general.ipa_host:
    name: host01.example.com
    description: Example host
    ip_address: 192.168.0.123
    ns_host_location: Lab
    ns_os_version: CentOS 7
    ns_hardware_platform: Lenovo T61
    mac_address:
      - "08:00:27:E3:B1:2D"
      - "52:54:00:BD:97:1E"
    state: present
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Generate a random password for bulk enrolment
  community.general.ipa_host:
    name: host01.example.com
    description: Example host
    ip_address: 192.168.0.123
    state: present
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret
    random_password: true

- name: Ensure host is disabled
  community.general.ipa_host:
    name: host01.example.com
    state: disabled
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure that all user certificates are removed
  community.general.ipa_host:
    name: host01.example.com
    user_certificate: []
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure host is absent
  community.general.ipa_host:
    name: host01.example.com
    state: absent
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret

- name: Ensure host and its DNS record is absent
  community.general.ipa_host:
    name: host01.example.com
    state: absent
    ipa_host: ipa.example.com
    ipa_user: admin
    ipa_pass: topsecret
    update_dns: true

[1mRETURN VALUES:[0m

   host    Host as returned by IPA API.
        returned: always
        type: dict

   host_diff  List of options that differ and would be changed.
        returned: if check mode and a difference is found
        type: list

