> MODULE [1mcommunity.general.dnsimple[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dnsimple.py)

  Manages domains and records using the DNSimple API, see the docs:
  http://developer.dnsimple.com/.

[1mOPTIONS[0m (red indicates it is required):

   account_api_token  Account API token. See `account_email' for more
                      information.
        default: null
        type: str

   account_email  Account email. If omitted, the environment variables
                  `DNSIMPLE_EMAIL' and `DNSIMPLE_API_TOKEN' will be
                  looked for.
                  If those variables are not found, a `.dnsimple' file
                  will be looked for, see:
                  https://github.com/mikemaccana/dnsimple-python#getting-started.
                  `.dnsimple' config files are only supported in
                  dnsimple-python<2.0.0.
        default: null
        type: str

   domain  Domain to work with. Can be the domain name (for example
           `mydomain.com') or the numeric ID of the domain in
           DNSimple.
           If omitted, a list of domains will be returned.
           If domain is present but the domain does not exist, it will
           be created.
        default: null
        type: str

   priority  Record priority.
        default: null
        type: int

   record  Record to add, if blank a record for the domain will be
           created, supports the wildcard (*).
        default: null
        type: str

   record_ids  List of records to ensure they either exist or do not
               exist.
        default: null
        elements: str
        type: list

   sandbox  Use the DNSimple sandbox environment.
            Requires a dedicated account in the dnsimple sandbox
            environment.
            Check https://developer.dnsimple.com/sandbox/ for more
            information.
        default: false
        type: bool

   solo    Whether the record should be the only one for that record
           type and record name.
           Only use with `state' is set to `present' on a record.
        default: false
        type: bool

   state   Whether the record should exist or not.
        choices: [present, absent]
        default: present
        type: str

   ttl     The TTL to give the new record in seconds.
        default: 3600
        type: int

   type    The type of DNS record to create.
        choices: [A, ALIAS, CNAME, MX, SPF, URL, TXT, NS, SRV, NAPTR, PTR, AAAA, SSHFP, HINFO, POOL,
          CAA]
        default: null
        type: str

   value   Record value.
           Must be specified when trying to ensure a record exists.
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

[1mREQUIREMENTS:[0m  dnsimple >= 2.0.0


[1mAUTHOR[0m: Alex Coomans (@drcapulet)

[1mEXAMPLES:[0m
- name: Authenticate using email and API token and fetch all domains
  community.general.dnsimple:
    account_email: test@example.com
    account_api_token: dummyapitoken
  delegate_to: localhost

- name: Delete a domain
  community.general.dnsimple:
    domain: my.com
    state: absent
  delegate_to: localhost

- name: Create a test.my.com A record to point to 127.0.0.1
  community.general.dnsimple:
    domain: my.com
    record: test
    type: A
    value: 127.0.0.1
  delegate_to: localhost
  register: record

- name: Delete record using record_ids
  community.general.dnsimple:
    domain: my.com
    record_ids: '{{ record["id"] }}'
    state: absent
  delegate_to: localhost

- name: Create a my.com CNAME record to example.com
  community.general.dnsimple:
    domain: my.com
    record: ''
    type: CNAME
    value: example.com
    state: present
  delegate_to: localhost

- name: Change TTL value for a record
  community.general.dnsimple:
    domain: my.com
    record: ''
    type: CNAME
    value: example.com
    ttl: 600
    state: present
  delegate_to: localhost

- name: Delete the record
  community.general.dnsimple:
    domain: my.com
    record: ''
    type: CNAME
    value: example.com
    state: absent
  delegate_to: localhost

