> MODULE [1mcommunity.general.netcup_dns[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/netcup_dns.py)

  Manages DNS records using the Netcup API, see the docs
  https://ccp.netcup.net/run/webservice/servers/endpoint.php.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  API key for authentication, must be obtained using the
            netcup CCP (https://ccp.netcup.net).
        type: str

   [1mapi_password[0m  API password for authentication, must be obtained
                 using the netcup CCP (https://ccp.netcup.net).
        type: str

   [1mcustomer_id[0m  Netcup customer ID.
        type: int

   [1mdomain[0m  Domainname the records should be added / removed.
        type: str

   priority  Record priority. Required for `type=MX'.
        default: null
        type: int

   record  Record to add or delete, supports wildcard (`*'). Default
           is `@' (that is, the zone name).
        aliases: [name]
        default: '@'
        type: str

   solo    Whether the record should be the only one for that record
           type and record name. Only use with `state=present'.
           This will delete all other records with the same record
           name and type.
        default: false
        type: bool

   state   Whether the record should exist or not.
        choices: [present, absent]
        default: present
        type: str

   timeout  HTTP(S) connection timeout in seconds.
        default: 5
        type: int

   [1mtype[0m    Record type.
           Support for `OPENPGPKEY', `SMIMEA' and `SSHFP' was added in
           community.general 8.1.0.
           Record types `OPENPGPKEY' and `SMIMEA' require nc-dnsapi >=
           0.1.5.
           Record type `SSHFP' requires nc-dnsapi >= 0.1.6.
        choices: [A, AAAA, MX, CNAME, CAA, SRV, TXT, TLSA, NS, DS, OPENPGPKEY, SMIMEA, SSHFP]
        type: str

   [1mvalue[0m   Record value.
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

[1mREQUIREMENTS:[0m  nc-dnsapi >= 0.1.3


[1mAUTHOR[0m: Nicolai Buchwitz (@nbuchwitz)

[1mEXAMPLES:[0m
- name: Create a record of type A
  community.general.netcup_dns:
    api_key: "..."
    api_password: "..."
    customer_id: "..."
    domain: "example.com"
    name: "mail"
    type: "A"
    value: "127.0.0.1"

- name: Delete that record
  community.general.netcup_dns:
    api_key: "..."
    api_password: "..."
    customer_id: "..."
    domain: "example.com"
    name: "mail"
    type: "A"
    value: "127.0.0.1"
    state: absent

- name: Create a wildcard record
  community.general.netcup_dns:
    api_key: "..."
    api_password: "..."
    customer_id: "..."
    domain: "example.com"
    name: "*"
    type: "A"
    value: "127.0.1.1"

- name: Set the MX record for example.com
  community.general.netcup_dns:
    api_key: "..."
    api_password: "..."
    customer_id: "..."
    domain: "example.com"
    type: "MX"
    value: "mail.example.com"

- name: Set a record and ensure that this is the only one
  community.general.netcup_dns:
    api_key: "..."
    api_password: "..."
    customer_id: "..."
    name: "demo"
    domain: "example.com"
    type: "AAAA"
    value: "::1"
    solo: true

- name: Increase the connection timeout to avoid problems with an unstable connection
  community.general.netcup_dns:
    api_key: "..."
    api_password: "..."
    customer_id: "..."
    domain: "example.com"
    name: "mail"
    type: "A"
    value: "127.0.0.1"
    timeout: 30

[1mRETURN VALUES:[0m

   records  List containing all records.
        elements: dict
        returned: success
        type: list
        contains:

           id  Internal ID of the record.
          returned: success
          sample: 12345
          type: int

           name  The record name.
          returned: success
          sample: fancy-hostname
          type: str

           priority  The record priority (only relevant if
                     `records[].type=MX').
          returned: success
          sample: 0
          type: int

           type  The record type.
          returned: success
          sample: A
          type: str

           value  The record destination.
          returned: success
          sample: 127.0.0.1
          type: str

