> MODULE [1mcommunity.general.udm_dns_record[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/udm_dns_record.py)

  This module allows to manage DNS records on a univention corporate
  server (UCS). It uses the Python API of the UCS to create a new
  object or edit it.

[1mOPTIONS[0m (red indicates it is required):

   data    Additional data for this record, for example `{'a':
           '192.0.2.1'}'.
           Required if `state=present'.
        default: {}
        type: dict

   [1mname[0m    Name of the record, this is also the DNS record. For
           example `www' for www.example.com.
           For PTR records this has to be the IP address.
        type: str

   state   Whether the DNS record is present or not.
        choices: [present, absent]
        default: present
        type: str

   [1mtype[0m    Define the record type. `host_record' is a A or AAAA
           record, `alias' is a CNAME, `ptr_record' is a PTR record,
           `srv_record' is a SRV record and `txt_record' is a TXT
           record.
           The available choices are: `host_record', `alias',
           `ptr_record', `srv_record', `txt_record'.
        type: str

   [1mzone[0m    Corresponding DNS zone for this record, for example
           `example.com'.
           For PTR records this has to be the full reverse zone (for
           example `1.1.192.in-addr.arpa').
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

[1mREQUIREMENTS:[0m  Univention, ipaddress (for `type=ptr_record')


[1mAUTHOR[0m: Tobias Rüetschi (@keachi)

[1mEXAMPLES:[0m
- name: Create a DNS record on a UCS
  community.general.udm_dns_record:
    name: www
    zone: example.com
    type: host_record
    data:
      a:
        - 192.0.2.1
        - 2001:0db8::42

- name: Create a DNS v4 PTR record on a UCS
  community.general.udm_dns_record:
    name: 192.0.2.1
    zone: 2.0.192.in-addr.arpa
    type: ptr_record
    data:
      ptr_record: "www.example.com."

- name: Create a DNS v6 PTR record on a UCS
  community.general.udm_dns_record:
    name: 2001:db8:0:0:0:ff00:42:8329
    zone: 2.4.0.0.0.0.f.f.0.0.0.0.0.0.0.0.0.0.0.0.8.b.d.0.1.0.0.2.ip6.arpa
    type: ptr_record
    data:
      ptr_record: "www.example.com."

