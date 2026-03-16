> MODULE [1mcommunity.general.dnsimple_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dnsimple_info.py)

  Retrieve existing records and domains from DNSimple API.

[1mOPTIONS[0m (red indicates it is required):

   [1maccount_id[0m  The account ID to query.
        type: str

   [1mapi_key[0m  The API key to use.
        type: str

   name    The domain name to retrieve info from.
           Will return all associated records for this domain if
           specified.
           If not specified, will return all domains associated with
           the account ID.
        default: null
        type: str

   record  The record to find.
           If specified, only this record will be returned instead of
           all records.
        default: null
        type: str

   sandbox  Whether or not to use sandbox environment.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Edward Hilgendorf (@edhilgendorf)

[1mEXAMPLES:[0m
- name: Get all domains from an account
  community.general.dnsimple_info:
    account_id: "1234"
    api_key: "1234"

- name: Get all records from a domain
  community.general.dnsimple_info:
    name: "example.com"
    account_id: "1234"
    api_key: "1234"

- name: Get all info from a matching record
  community.general.dnsimple_info:
    name: "example.com"
    record: "subdomain"
    account_id: "1234"
    api_key: "1234"

[1mRETURN VALUES:[0m

   dnsimple_domain_info  Returns a list of dictionaries of all domains
                         associated with the supplied account ID.
        elements: dict
        returned: success when `name' is not specified
        sample: [{account_id: 1234, created_at: '2021-10-16T21:25:42Z', id: 123456, last_transferred_at: null,
            name: example.com, reverse: false, secondary: false, updated_at: '2021-11-10T20:22:50Z'}]
        type: list
        contains:

           account_id  The account ID.
          type: int

           created_at  When the domain entry was created.
          type: str

           id  ID of the entry.
          type: int

           last_transferred_at  Date the domain was transferred, or
                                empty if not.
          type: str

           name  Name of the record.
          type: str

           reverse  Whether or not it is a reverse zone record.
          type: bool

           updated_at  When the domain entry was updated.
          type: str

   dnsimple_record_info  Returns a list of dictionaries that match the
                         record supplied.
        elements: dict
        returned: success when `name' and `record' are specified
        sample: [{content: 1.2.3.4, created_at: '2021-11-15T23:55:51Z', id: 123456, name: catheadbiscuit,
            parent_id: null, priority: null, regions: [global], system_record: false, ttl: 3600,
            type: A, updated_at: '2021-11-15T23:55:51Z', zone_id: example.com}]
        type: list
        contains:

           content  Content of the returned record.
          type: str

           created_at  When the domain entry was created.
          type: str

           id  ID of the entry.
          type: int

           name  Name of the record.
          type: str

           parent_id  Parent record or null.
          type: int

           priority  Priority setting of the record.
          type: str

           regions  List of regions where the record is available.
          type: list

           system_record  Whether or not it is a system record.
          type: bool

           ttl  Record TTL.
          type: int

           type  Record type.
          type: str

           updated_at  When the domain entry was updated.
          type: str

           zone_id  ID of the zone that the record is associated with.
          type: str

   dnsimple_records_info  Returns a list of dictionaries with all
                          records for the domain supplied.
        elements: dict
        returned: success when `name' is specified, but `record' is not
        sample: [{content: ns1.dnsimple.com admin.dnsimple.com, created_at: '2021-10-16T19:07:34Z',
            id: 12345, name: catheadbiscuit, parent_id: null, priority: null, regions: [global],
            system_record: true, ttl: 3600, type: SOA, updated_at: '2021-11-15T23:55:51Z',
            zone_id: example.com}]
        type: list
        contains:

           content  Content of the returned record.
          type: str

           created_at  When the domain entry was created.
          type: str

           id  ID of the entry.
          type: int

           name  Name of the record.
          type: str

           parent_id  Parent record or null.
          type: int

           priority  Priority setting of the record.
          type: str

           regions  List of regions where the record is available.
          type: list

           system_record  Whether or not it is a system record.
          type: bool

           ttl  Record TTL.
          type: int

           type  Record type.
          type: str

           updated_at  When the domain entry was updated.
          type: str

           zone_id  ID of the zone that the record is associated with.
          type: str

