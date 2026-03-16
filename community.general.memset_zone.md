> MODULE [1mcommunity.general.memset_zone[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/memset_zone.py)

  Manage DNS zones in a Memset account.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  The API key obtained from the Memset control panel.
        type: str

   force   Forces deletion of a zone and all zone domains/zone records
           it contains.
        default: false
        type: bool

   [1mname[0m    The zone nickname; usually the same as the main domain.
           Ensure this value has at most 250 characters.
        aliases: [nickname]
        type: str

   [1mstate[0m   Indicates desired state of resource.
        choices: [absent, present]
        type: str

   ttl     The default TTL for all records created in the zone. This
           must be a valid int from
           https://www.memset.com/apidocs/methods_dns.html#dns.zone_create.
        choices: [0, 300, 600, 900, 1800, 3600, 7200, 10800, 21600, 43200, 86400]
        default: 0
        type: int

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

[1mAUTHOR[0m: Simon Weald (@glitchcrab)

[1mEXAMPLES:[0m
# Create the zone 'test'
- name: Create zone
  community.general.memset_zone:
    name: test
    state: present
    api_key: 5eb86c9196ab03919abcf03857163741
    ttl: 300
  delegate_to: localhost

# Force zone deletion
- name: Force delete zone
  community.general.memset_zone:
    name: test
    state: absent
    api_key: 5eb86c9196ab03919abcf03857163741
    force: true
  delegate_to: localhost

[1mRETURN VALUES:[0m

   memset_api  Zone info from the Memset API.
        returned: when state == present
        type: complex
        contains:

           domains  List of domains in this zone.
          returned: always
          sample: []
          type: list

           id  Zone ID.
          returned: always
          sample: b0bb1ce851aeea6feeb2dc32fe83bf9c
          type: str

           nickname  Zone name.
          returned: always
          sample: example.com
          type: str

           records  List of DNS records for domains in this zone.
          returned: always
          sample: []
          type: list

           ttl  Default TTL for domains in this zone.
          returned: always
          sample: 300
          type: int

