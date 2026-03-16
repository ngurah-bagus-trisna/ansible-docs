> MODULE [1mcommunity.general.udm_dns_zone[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/udm_dns_zone.py)

  This module allows to manage DNS zones on a univention corporate
  server (UCS). It uses the Python API of the UCS to create a new
  object or edit it.

[1mOPTIONS[0m (red indicates it is required):

   contact  Contact person in the SOA record.
        default: ''
        type: str

   expire  Specifies the upper limit on the time interval that can
           elapse before the zone is no longer authoritative.
        default: 604800
        type: int

   interfaces  List of interface IP addresses, on which the server
               should response this zone. Required if `state=present'.
        default: []
        elements: str
        type: list

   mx      List of MX servers. (Must declared as A or AAAA records).
        default: []
        elements: str
        type: list

   nameserver  List of appropriate name servers. Required if
               `state=present'.
        default: []
        elements: str
        type: list

   refresh  Interval before the zone should be refreshed.
        default: 3600
        type: int

   retry   Interval that should elapse before a failed refresh should
           be retried.
        default: 1800
        type: int

   state   Whether the DNS zone is present or not.
        choices: [present, absent]
        default: present
        type: str

   ttl     Minimum TTL field that should be exported with any RR from
           this zone.
        default: 600
        type: int

   [1mtype[0m    Define if the zone is a forward or reverse DNS zone.
           The available choices are: `forward_zone', `reverse_zone'.
        type: str

   [1mzone[0m    DNS zone name, for example `example.com'.
        aliases: [name]
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: partial

[1mAUTHOR[0m: Tobias Rüetschi (@keachi)

[1mEXAMPLES:[0m
- name: Create a DNS zone on a UCS
  community.general.udm_dns_zone:
    zone: example.com
    type: forward_zone
    nameserver:
      - ucs.example.com
    interfaces:
      - 192.0.2.1

