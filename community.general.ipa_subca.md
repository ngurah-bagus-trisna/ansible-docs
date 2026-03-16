> MODULE [1mcommunity.general.ipa_subca[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipa_subca.py)

  Add, modify, enable, disable and delete an IPA Lightweight Sub
  Certificate Authorities using IPA API.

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

   state   State to ensure.
           States `disable' and `enable' are available for FreeIPA
           4.4.2 version and onwards.
        choices: [absent, disabled, enabled, present]
        default: present
        type: str

   subca_desc  The Sub Certificate Authority's description.
        default: null
        type: str

   [1msubca_name[0m  The Sub Certificate Authority name which needs to be
               managed.
        aliases: [name]
        type: str

   [1msubca_subject[0m  The Sub Certificate Authority's Subject, for example
                  `CN=SampleSubCA1,O=testrelm.test'.
        type: str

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

[1mAUTHOR[0m: Abhijeet Kasurde (@Akasurde)

[1mEXAMPLES:[0m
- name: Ensure IPA Sub CA is present
  community.general.ipa_subca:
    ipa_host: spider.example.com
    ipa_pass: Passw0rd!
    state: present
    subca_name: AnsibleSubCA1
    subca_subject: 'CN=AnsibleSubCA1,O=example.com'
    subca_desc: Ansible Sub CA

- name: Ensure that IPA Sub CA is removed
  community.general.ipa_subca:
    ipa_host: spider.example.com
    ipa_pass: Passw0rd!
    state: absent
    subca_name: AnsibleSubCA1

- name: Ensure that IPA Sub CA is disabled
  community.general.ipa_subca:
    ipa_host: spider.example.com
    ipa_pass: Passw0rd!
    state: disable
    subca_name: AnsibleSubCA1

[1mRETURN VALUES:[0m

   subca   IPA Sub CA record as returned by IPA API.
        returned: always
        type: dict

