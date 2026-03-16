> MODULE [1mcommunity.general.memset_zone_record[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/memset_zone_record.py)

  Manage DNS records in a Memset account.

[1mOPTIONS[0m (red indicates it is required):

   [1maddress[0m  The address for this record (can be IP or text string
            depending on record type).
        aliases: [ip, data]
        type: str

   [1mapi_key[0m  The API key obtained from the Memset control panel.
        type: str

   priority  `SRV' and `TXT' record priority, in the range 0 > 999
             (inclusive).
        default: 0
        type: int

   record  The subdomain to create.
        default: ''
        type: str

   relative  If set then the current domain is added onto the address
             field for `CNAME', `MX', `NS' and `SRV'record types.
        default: false
        type: bool

   state   Indicates desired state of resource.
        choices: [absent, present]
        default: present
        type: str

   ttl     The record's TTL in seconds (will inherit zone's TTL if not
           explicitly set). This must be a valid int from
           https://www.memset.com/apidocs/methods_dns.html#dns.zone_record_create.
        choices: [0, 300, 600, 900, 1800, 3600, 7200, 10800, 21600, 43200, 86400]
        default: 0
        type: int

   [1mtype[0m    The type of DNS record to create.
        choices: [A, AAAA, CNAME, MX, NS, SRV, TXT]
        type: str

   [1mzone[0m    The name of the zone to which to add the record to.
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

[1mNOTES:[0m
      * Zones can be thought of as a logical group of domains,
        all of which share the same DNS records (in other words
        they point to the same IP). An API key generated using
        the Memset customer control panel is needed with the
        following minimum scope - `dns.zone_create',
        `dns.zone_delete', `dns.zone_list'.
      * Currently this module can only create one DNS record at
        a time. Multiple records should be created using `loop'.

[1mAUTHOR[0m: Simon Weald (@glitchcrab)

[1mEXAMPLES:[0m
# Create DNS record for www.domain.com
- name: Create DNS record
  community.general.memset_zone_record:
    api_key: dcf089a2896940da9ffefb307ef49ccd
    state: present
    zone: domain.com
    type: A
    record: www
    address: 1.2.3.4
    ttl: 300
    relative: false
  delegate_to: localhost

# create an SPF record for domain.com
- name: Create SPF record for domain.com
  community.general.memset_zone_record:
    api_key: dcf089a2896940da9ffefb307ef49ccd
    state: present
    zone: domain.com
    type: TXT
    address: "v=spf1 +a +mx +ip4:a1.2.3.4 ?all"
  delegate_to: localhost

# create multiple DNS records
- name: Create multiple DNS records
  community.general.memset_zone_record:
    api_key: dcf089a2896940da9ffefb307ef49ccd
    zone: "{{ item.zone }}"
    type: "{{ item.type }}"
    record: "{{ item.record }}"
    address: "{{ item.address }}"
  delegate_to: localhost
  with_items:
    - {'zone': 'domain1.com', 'type': 'A', 'record': 'www', 'address': '1.2.3.4'}
    - {'zone': 'domain2.com', 'type': 'A', 'record': 'mail', 'address': '4.3.2.1'}

[1mRETURN VALUES:[0m

   memset_api  Record info from the Memset API.
        returned: when state == present
        type: complex
        contains:

           address  Record content (may be an IP, string or blank
                    depending on record type).
          returned: always
          sample: 1.1.1.1
          type: str

           id  Record ID.
          returned: always
          sample: b0bb1ce851aeea6feeb2dc32fe83bf9c
          type: str

           priority  Priority for `MX' and `SRV' records.
          returned: always
          sample: 10
          type: int

           record  Name of record.
          returned: always
          sample: www
          type: str

           relative  Adds the current domain onto the address field
                     for `CNAME', `MX', `NS' and `SRV' types.
          returned: always
          sample: false
          type: bool

           ttl  Record TTL.
          returned: always
          sample: 10
          type: int

           type  Record type.
          returned: always
          sample: AAAA
          type: str

           zone_id  Zone ID.
          returned: always
          sample: b0bb1ce851aeea6feeb2dc32fe83bf9c
          type: str

