> MODULE [1mcommunity.general.cloudflare_dns[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/cloudflare_dns.py)

  Manages DNS records using the Cloudflare API, see the docs:
  https://api.cloudflare.com/.

[1mOPTIONS[0m (red indicates it is required):

   account_api_key  Account API key.
                    Required for API keys authentication.
                    You can obtain your API key from the bottom of the
                    Cloudflare 'My Account' page, found here:
                    https://dash.cloudflare.com/.
        aliases: [account_api_token]
        default: null
        type: str

   account_email  Account email. Required for API keys authentication.
        default: null
        type: str

   algorithm  Algorithm number.
              Required for `type=DS' and `type=SSHFP' when
              `state=present'.
        default: null
        type: int

   api_token  API token.
              Required for API token authentication.
              You can obtain your API token from the bottom of the
              Cloudflare 'My Account' page, found here:
              https://dash.cloudflare.com/.
              Can be specified in `CLOUDFLARE_TOKEN' environment
              variable since community.general 2.0.0.
        default: null
        type: str

   cert_usage  Certificate usage number.
               Required for `type=TLSA' when `state=present'.
        choices: [0, 1, 2, 3]
        default: null
        type: int

   comment  Comments or notes about the DNS record.
        default: null
        type: str

   flag    Issuer Critical Flag.
           Required for `type=CAA' when `state=present'.
        choices: [0, 1]
        default: null
        type: int

   hash_type  Hash type number.
              Required for `type=DS', `type=SSHFP' and `type=TLSA'
              when `state=present'.
        choices: [1, 2]
        default: null
        type: int

   key_tag  DNSSEC key tag.
            Needed for `type=DS' when `state=present'.
        default: null
        type: int

   port    Service port.
           Required for `type=SRV' and `type=TLSA'.
        default: null
        type: int

   priority  Record priority.
             Required for `type=MX' and `type=SRV'.
        default: 1
        type: int

   proto   Service protocol. Required for `type=SRV' and `type=TLSA'.
           Common values are TCP and UDP.
        default: null
        type: str

   proxied  Proxy through Cloudflare network or just use DNS.
        default: false
        type: bool

   record  Record to add.
           Required if `state=present'.
           Default is `@' (that is, the zone name).
        aliases: [name]
        default: '@'
        type: str

   selector  Selector number.
             Required for `type=TLSA' when `state=present'.
        choices: [0, 1]
        default: null
        type: int

   service  Record service.
            Required for `type=SRV'.
        default: null
        type: str

   solo    Whether the record should be the only one for that record
           type and record name.
           Only use with `state=present'.
           This will delete all other records with the same record
           name and type.
        default: null
        type: bool

   state   Whether the record(s) should exist or not.
        choices: [absent, present]
        default: present
        type: str

   tag     CAA issue restriction.
           Required for `type=CAA' when `state=present'.
        choices: [issue, issuewild, iodef]
        default: null
        type: str

   tags    Custom tags for the DNS record.
        default: null
        elements: str
        type: list

   timeout  Timeout for Cloudflare API calls.
        default: 30
        type: int

   ttl     The TTL to give the new record.
           Must be between `120' and `2,147,483,647' seconds, or `1'
           for automatic.
        default: 1
        type: int

   type    The type of DNS record to create. Required if
           `state=present'.
           Support for `SPF' has been removed from community.general
           9.0.0 since that record type is no longer supported by
           CloudFlare.
        choices: [A, AAAA, CNAME, DS, MX, NS, SRV, SSHFP, TLSA, CAA, TXT]
        default: null
        type: str

   value   The record value.
           Required for `state=present'.
        aliases: [content]
        default: null
        type: str

   weight  Service weight.
           Required for `type=SRV'.
        default: 1
        type: int

   [1mzone[0m    The name of the Zone to work with (for example
           `example.com').
           The Zone must already exist.
        aliases: [domain]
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

[1mAUTHOR[0m: Michael Gruener (@mgruener)

[1mEXAMPLES:[0m
- name: Create a test.example.net A record to point to 127.0.0.1
  community.general.cloudflare_dns:
    zone: example.net
    record: test
    type: A
    value: 127.0.0.1
    account_email: test@example.com
    account_api_key: dummyapitoken
  register: record

- name: Create a record using api token
  community.general.cloudflare_dns:
    zone: example.net
    record: test
    type: A
    value: 127.0.0.1
    api_token: dummyapitoken

- name: Create a record with comment and tags
  community.general.cloudflare_dns:
    zone: example.net
    record: test
    type: A
    value: 127.0.0.1
    comment: Local test website
    tags:
      - test
      - local
    api_token: dummyapitoken

- name: Create a example.net CNAME record to example.com
  community.general.cloudflare_dns:
    zone: example.net
    type: CNAME
    value: example.com
    account_email: test@example.com
    account_api_key: dummyapitoken
    state: present

- name: Change its TTL
  community.general.cloudflare_dns:
    zone: example.net
    type: CNAME
    value: example.com
    ttl: 600
    account_email: test@example.com
    account_api_key: dummyapitoken
    state: present

- name: Delete the record
  community.general.cloudflare_dns:
    zone: example.net
    type: CNAME
    value: example.com
    account_email: test@example.com
    account_api_key: dummyapitoken
    state: absent

- name: Create a example.net CNAME record to example.com and proxy through Cloudflare's network
  community.general.cloudflare_dns:
    zone: example.net
    type: CNAME
    value: example.com
    proxied: true
    account_email: test@example.com
    account_api_key: dummyapitoken
    state: present

# This deletes all other TXT records named "test.example.net"
- name: Create TXT record "test.example.net" with value "unique value"
  community.general.cloudflare_dns:
    domain: example.net
    record: test
    type: TXT
    value: unique value
    solo: true
    account_email: test@example.com
    account_api_key: dummyapitoken
    state: present

- name: Create an SRV record _foo._tcp.example.net
  community.general.cloudflare_dns:
    domain: example.net
    service: foo
    proto: tcp
    port: 3500
    priority: 10
    weight: 20
    type: SRV
    value: fooserver.example.net

- name: Create a SSHFP record login.example.com
  community.general.cloudflare_dns:
    zone: example.com
    record: login
    type: SSHFP
    algorithm: 4
    hash_type: 2
    value: 9dc1d6742696d2f51ca1f1a78b3d16a840f7d111eb9454239e70db31363f33e1

- name: Create a TLSA record _25._tcp.mail.example.com
  community.general.cloudflare_dns:
    zone: example.com
    record: mail
    port: 25
    proto: tcp
    type: TLSA
    cert_usage: 3
    selector: 1
    hash_type: 1
    value: 6b76d034492b493e15a7376fccd08e63befdad0edab8e442562f532338364bf3

- name: Create a CAA record subdomain.example.com
  community.general.cloudflare_dns:
    zone: example.com
    record: subdomain
    type: CAA
    flag: 0
    tag: issue
    value: ca.example.com

- name: Create a DS record for subdomain.example.com
  community.general.cloudflare_dns:
    zone: example.com
    record: subdomain
    type: DS
    key_tag: 5464
    algorithm: 8
    hash_type: 2
    value: B4EB5AC4467D2DFB3BAF9FB9961DC1B6FED54A58CDFAA3E465081EC86F89BFAB

[1mRETURN VALUES:[0m

   record  A dictionary containing the record data.
        returned: success, except on record deletion
        type: complex
        contains:

           comment  Comments or notes about the DNS record.
          returned: success
          sample: Domain verification record
          type: str
          added in: version 10.1.0 of community.general

           comment_modified_on  When the record comment was last
                                modified. Omitted if there is no
                                comment.
          returned: success
          sample: '2024-01-01T05:20:00.12345Z'
          type: str
          added in: version 10.1.0 of community.general

           content  The record content (details depend on record
                    type).
          returned: success
          sample: 192.0.2.91
          type: str

           created_on  The record creation date.
          returned: success
          sample: '2016-03-25T19:09:42.516553Z'
          type: str

           data  Additional record data.
          returned: success, if type is SRV, DS, SSHFP TLSA or CAA
          sample:
            name: jabber
            port: 8080
            priority: 10
            proto: _tcp
            service: _xmpp
            target: jabberhost.sample.com
            weight: 5
          type: dict

           id  The record ID.
          returned: success
          sample: f9efb0549e96abcb750de63b38c9576e
          type: str

           locked  No documentation available.
          returned: success
          sample: false
          type: bool

           meta  Extra Cloudflare-specific information about the
                 record.
          returned: success
          sample:
            auto_added: false
          type: dict

           modified_on  Record modification date.
          returned: success
          sample: '2016-03-25T19:09:42.516553Z'
          type: str

           name  The record name as FQDN (including _service and
                 _proto for SRV).
          returned: success
          sample: www.sample.com
          type: str

           priority  Priority of the MX record.
          returned: success, if type is MX
          sample: 10
          type: int

           proxiable  Whether this record can be proxied through
                      Cloudflare.
          returned: success
          sample: false
          type: bool

           proxied  Whether the record is proxied through Cloudflare.
          returned: success
          sample: false
          type: bool

           tags  Custom tags for the DNS record.
          elements: str
          returned: success
          sample: [production, app]
          type: list
          added in: version 10.1.0 of community.general

           tags_modified_on  When the record tags were last modified.
                             Omitted if there are no tags.
          returned: success
          sample: '2025-01-01T05:20:00.12345Z'
          type: str
          added in: version 10.1.0 of community.general

           ttl  The time-to-live for the record.
          returned: success
          sample: 300
          type: int

           type  The record type.
          returned: success
          sample: A
          type: str

           zone_id  The ID of the zone containing the record.
          returned: success
          sample: abcede0bf9f0066f94029d2e6b73856a
          type: str

           zone_name  The name of the zone containing the record.
          returned: success
          sample: sample.com
          type: str

