> MODULE [1mcommunity.general.krb_ticket[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/krb_ticket.py)

  Manage Kerberos tickets with `kinit', `klist' and `kdestroy' base
  utilities.
  See
  https://web.mit.edu/kerberos/krb5-1.12/doc/user/user_commands/index.html
  for reference.

[1mOPTIONS[0m (red indicates it is required):

   address_restricted  Request tickets restricted to the host's local
                       address or non-restricted.
        default: null
        type: bool

   anonymous  Requests anonymous processing.
        default: null
        type: bool

   cache_name  Use `cache_name' as the ticket cache name and location.
               If this option is not used, the default cache name and
               location are used.
               The default credentials cache may vary between systems.
               If not set the the value of `KRB5CCNAME' environment
               variable will be used instead, its value is used to
               name the default ticket cache.
        default: null
        type: str

   canonicalization  Requests canonicalization of the principal name,
                     and allows the KDC to reply with a different
                     client principal from the one requested.
        default: null
        type: bool

   enterprise  Treats the principal name as an enterprise name
               (implies the `canonicalization' option).
        default: null
        type: bool

   forwardable  Request forwardable or non-forwardable tickets.
        default: null
        type: bool

   kdestroy_all  When `state=absent' destroys all credential caches in
                 collection.
                 Equivalent of running `kdestroy -A'.
        default: null
        type: bool

   keytab  Requests a ticket, obtained from a key in the local host's
           keytab.
           If `keytab_path' is not specified will try to use default
           client keytab path (`-i' option).
        default: null
        type: bool

   keytab_path  Use when `keytab=true' to specify path to a keytab
                file.
                It is required to specify `password' or `keytab_path'.
        default: null
        type: path

   lifetime  Requests a ticket with the lifetime, if the `lifetime' is
             not specified, the default ticket lifetime is used.
             Specifying a ticket lifetime longer than the maximum
             ticket lifetime (configured by each site) will not
             override the configured maximum ticket lifetime.
             The value for `lifetime' must be followed by one of the
             following suffixes: `s' - seconds, `m' - minutes, `h' -
             hours, `d' - days.
             You cannot mix units; a value of `3h30m' will result in
             an error.
             See
             https://web.mit.edu/kerberos/krb5-1.12/doc/basic/date_format.html
             for reference.
        default: null
        type: str

   password  Principal password.
             It is required to specify `password' or `keytab_path'.
        default: null
        type: str

   principal  The principal name.
              If not set, the user running this module will be used.
        default: null
        type: str

   proxiable  Request proxiable or non-proxiable tickets.
        default: null
        type: bool

   renewable  Requests renewable tickets, with a total lifetime equal
              to `renewable'.
              The value for `renewable' must be followed by one of the
              following delimiters: `s' - seconds, `m' - minutes, `h'
              - hours, `d' - days.
              You cannot mix units; a value of `3h30m' will result in
              an error.
              See
              https://web.mit.edu/kerberos/krb5-1.12/doc/basic/date_format.html
              for reference.
        default: null
        type: str

   renewal  Requests renewal of the ticket-granting ticket.
            Note that an expired ticket cannot be renewed, even if the
            ticket is still within its renewable life.
        default: null
        type: bool

   start_time  Requests a postdated ticket.
               Postdated tickets are issued with the invalid flag set,
               and need to be resubmitted to the KDC for validation
               before use.
               `start_time' specifies the duration of the delay before
               the ticket can become valid.
               You can use absolute time formats, for example `July
               27, 2012 at 20:30' you would neet to set
               `start_time=20120727203000'.
               You can also use time duration format similar to
               `lifetime' or `renewable'.
               See
               https://web.mit.edu/kerberos/krb5-1.12/doc/basic/date_format.html
               for reference.
        default: null
        type: str

   state   The state of the Kerberos ticket.
           `present' is equivalent of `kinit' command.
           `absent' is equivalent of `kdestroy' command.
        choices: [present, absent]
        default: present
        type: str

   validate  Requests that the ticket-granting ticket in the cache
             (with the invalid flag set) be passed to the KDC for
             validation.
             If the ticket is within its requested time range, the
             cache is replaced with the validated ticket.
        default: null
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

[1mREQUIREMENTS:[0m  krb5-user and krb5-config packages


[1mAUTHOR[0m: Alexander Bakanovskii (@abakanovskii)

[1mEXAMPLES:[0m
- name: Get Kerberos ticket using default principal
  community.general.krb_ticket:
    password: some_password

- name: Get Kerberos ticket using keytab
  community.general.krb_ticket:
    keytab: true
    keytab_path: /etc/ipa/file.keytab

- name: Get Kerberos ticket with a lifetime of 7 days
  community.general.krb_ticket:
    password: some_password
    lifetime: 7d

- name: Get Kerberos ticket with a starting time of July 2, 2024, 1:35:30 p.m.
  community.general.krb_ticket:
    password: some_password
    start_time: "240702133530"

- name: Get Kerberos ticket using principal name
  community.general.krb_ticket:
    password: some_password
    principal: admin

- name: Get Kerberos ticket using principal with realm
  community.general.krb_ticket:
    password: some_password
    principal: admin@IPA.TEST

- name: Check for existence by ticket cache
  community.general.krb_ticket:
    cache_name: KEYRING:persistent:0:0

- name: Make sure default ticket is destroyed
  community.general.krb_ticket:
    state: absent

- name: Make sure specific ticket destroyed by principal
  community.general.krb_ticket:
    state: absent
    principal: admin@IPA.TEST

- name: Make sure specific ticket destroyed by cache_name
  community.general.krb_ticket:
    state: absent
    cache_name: KEYRING:persistent:0:0

- name: Make sure all tickets are destroyed
  community.general.krb_ticket:
    state: absent
    kdestroy_all: true

