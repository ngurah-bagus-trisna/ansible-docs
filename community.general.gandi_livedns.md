> MODULE [1mcommunity.general.gandi_livedns[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gandi_livedns.py)

  Manages DNS records by the Gandi LiveDNS API, see the docs:
  https://doc.livedns.gandi.net/.

[1mOPTIONS[0m (red indicates it is required):

   api_key  Account API token.
            Note that these type of keys are deprecated and might stop
            working at some point. Use personal access tokens instead.
            One of `personal_access_token' and `api_key' must be
            specified.
        default: null
        type: str

   [1mdomain[0m  The name of the Domain to work with (for example,
           `example.com').
        type: str

   personal_access_token  Scoped API token.
                          One of `personal_access_token' and `api_key'
                          must be specified.
        default: null
        type: str

   [1mrecord[0m  Record to add.
        type: str

   state   Whether the record(s) should exist or not.
        choices: [absent, present]
        default: present
        type: str

   ttl     The TTL to give the new record.
           Required when `state=present'.
        default: null
        type: int

   [1mtype[0m    The type of DNS record to create.
        type: str

   values  The record values.
           Required when `state=present'.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Gregory Thiemonge (@gthiemonge)

[1mEXAMPLES:[0m
- name: Create a test A record to point to 127.0.0.1 in the my.com domain
  community.general.gandi_livedns:
    domain: my.com
    record: test
    type: A
    values:
      - 127.0.0.1
    ttl: 7200
    personal_access_token: dummytoken
  register: record

- name: Create a mail CNAME record to www.my.com domain
  community.general.gandi_livedns:
    domain: my.com
    type: CNAME
    record: mail
    values:
      - www
    ttl: 7200
    personal_access_token: dummytoken
    state: present

- name: Change its TTL
  community.general.gandi_livedns:
    domain: my.com
    type: CNAME
    record: mail
    values:
      - www
    ttl: 10800
    personal_access_token: dummytoken
    state: present

- name: Delete the record
  community.general.gandi_livedns:
    domain: my.com
    type: CNAME
    record: mail
    personal_access_token: dummytoken
    state: absent

- name: Use a (deprecated) API Key
  community.general.gandi_livedns:
    domain: my.com
    record: test
    type: A
    values:
      - 127.0.0.1
    ttl: 7200
    api_key: dummyapikey

[1mRETURN VALUES:[0m

   record  A dictionary containing the record data.
        returned: success, except on record deletion
        type: dict
        contains:

           domain  The domain associated with the record.
          returned: success
          sample: my.com
          type: str

           record  The record name.
          returned: success
          sample: www
          type: str

           ttl  The time-to-live for the record.
          returned: success
          sample: 300
          type: int

           type  The record type.
          returned: success
          sample: A
          type: str

           values  The record content (details depend on record type).
          elements: str
          returned: success
          sample: [192.0.2.91, 192.0.2.92]
          type: list

