> MODULE [1mcommunity.general.ipwcli_dns[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ipwcli_dns.py)

  Manage DNS records for the Ericsson IPWorks DNS server. The module
  will use the `ipwcli' to deploy the DNS records.

[1mOPTIONS[0m (red indicates it is required):

   address  The IP address for the A or AAAA record.
            Required for `type=A' or `type=AAAA'.
        default: null
        type: str

   [1mcontainer[0m  Sets the container zone for the record.
        type: str

   [1mdnsname[0m  Name of the record.
        type: str

   flags   Sets one of the possible flags of NAPTR record.
           Required for `type=NAPTR'.
        choices: [S, A, U, P]
        default: null
        type: str

   order   Sets the order of the NAPTR record.
           Required for `type=NAPTR'.
        default: null
        type: int

   [1mpassword[0m  Password to login on ipwcli.
        type: str

   port    Sets the port of the SRV record.
           Required for `type=SRV'.
        default: null
        type: int

   preference  Sets the preference of the NAPTR record.
               Required for `type=NAPTR'.
        default: null
        type: int

   priority  Sets the priority of the SRV record.
        default: 10
        type: int

   replacement  Sets the replacement of the NAPTR record.
                Required for `type=NAPTR'.
        default: null
        type: str

   service  Sets the service of the NAPTR record.
            Required for `type=NAPTR'.
        default: null
        type: str

   state   Whether the record should exist or not.
        choices: [absent, present]
        default: present
        type: str

   target  Sets the target of the SRV record.
           Required for `type=SRV'.
        default: null
        type: str

   ttl     Sets the TTL of the record.
        default: 3600
        type: int

   [1mtype[0m    Type of the record.
        choices: [NAPTR, SRV, A, AAAA]
        type: str

   [1musername[0m  Username to login on ipwcli.
        type: str

   weight  Sets the weight of the SRV record.
        default: 10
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
      * To make the DNS record changes effective, you need to
        run `update dnsserver' on the ipwcli.

[1mREQUIREMENTS:[0m  ipwcli (installed on Ericsson IPWorks)


[1mAUTHOR[0m: Christian Wollinger (@cwollinger)

[1mEXAMPLES:[0m
- name: Create A record
  community.general.ipwcli_dns:
    dnsname: example.com
    type: A
    container: ZoneOne
    address: 127.0.0.1

- name: Remove SRV record if exists
  community.general.ipwcli_dns:
    dnsname: _sip._tcp.test.example.com
    type: SRV
    container: ZoneOne
    ttl: 100
    state: absent
    target: example.com
    port: 5060

- name: Create NAPTR record
  community.general.ipwcli_dns:
    dnsname: test.example.com
    type: NAPTR
    preference: 10
    container: ZoneOne
    ttl: 100
    order: 10
    service: 'SIP+D2T'
    replacement: '_sip._tcp.test.example.com.'
    flags: S

[1mRETURN VALUES:[0m

   record  The created record from the input params.
        returned: always
        type: str

