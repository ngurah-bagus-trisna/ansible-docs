> MODULE [1mcommunity.general.dnsmadeeasy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dnsmadeeasy.py)

  Manages DNS records using the v2 REST API of the DNS Made Easy
  service. It handles records only; there is no manipulation of
  domains or monitor/account support yet. See:
  https://www.dnsmadeeasy.com/integration/restapi/.

[1mOPTIONS[0m (red indicates it is required):

   [1maccount_key[0m  Account API Key.
        type: str

   [1maccount_secret[0m  Account Secret Key.
        type: str

   autoFailover  If true, fallback to the primary IP address is manual
                 after a failover.
                 If false, fallback to the primary IP address is
                 automatic after a failover.
        default: false
        type: bool

   contactList  Name or ID of the contact list that the monitor will
                notify.
                The default `''' means the Account Owner.
        default: null
        type: str

   [1mdomain[0m  Domain to work with. Can be the domain name (for example
           `mydomain.com') or the numeric ID of the domain in DNS Made
           Easy (for example `839989') for faster resolution.
        type: str

   failover  If `true', add or change the failover. This is applicable
             only for A records.
        default: false
        type: bool

   httpFile  The file at the Fqdn that the monitor queries for HTTP or
             HTTPS.
        default: null
        type: str

   httpFqdn  The fully qualified domain name used by the monitor.
        default: null
        type: str

   httpQueryString  The string in the httpFile that the monitor
                    queries for HTTP or HTTPS.
        default: null
        type: str

   ip1     Primary IP address for the failover.
           Required if adding or changing the monitor or failover.
        default: null
        type: str

   ip2     Secondary IP address for the failover.
           Required if adding or changing the failover.
        default: null
        type: str

   ip3     Tertiary IP address for the failover.
        default: null
        type: str

   ip4     Quaternary IP address for the failover.
        default: null
        type: str

   ip5     Quinary IP address for the failover.
        default: null
        type: str

   maxEmails  Number of emails sent to the contact list by the
              monitor.
        default: 1
        type: int

   monitor  If `true', add or change the monitor. This is applicable
            only for A records.
        default: false
        type: bool

   port    Port used by the monitor.
        default: 80
        type: int

   protocol  Protocol used by the monitor.
        choices: [TCP, UDP, HTTP, DNS, SMTP, HTTPS]
        default: HTTP
        type: str

   record_name  Record name to get/create/delete/update. If
                record_name is not specified; all records for the
                domain will be returned in "result" regardless of the
                state argument.
        default: null
        type: str

   record_ttl  Record's "Time-To-Live". Number of seconds the record
               remains cached in DNS servers.
        default: 1800
        type: int

   record_type  Record type.
        choices: [A, AAAA, CNAME, ANAME, HTTPRED, MX, NS, PTR, SRV, TXT]
        default: null
        type: str

   record_value  Record value. HTTPRED: <redirection URL>, MX:
                 <priority> <target name>, NS: <name server>, PTR:
                 <target name>, SRV: <priority> <weight> <port>
                 <target name>, TXT: <text value>".
                 If record_value is not specified; no changes will be
                 made and the record will be returned in 'result' (in
                 other words, this module can be used to fetch a
                 record's current ID, type, and ttl).
        default: null
        type: str

   sandbox  Decides if the sandbox API should be used. Otherwise
            (default) the production API of DNS Made Easy is used.
        default: false
        type: bool

   sensitivity  Number of checks the monitor performs before a
                failover occurs where Low = 8, Medium = 5,and High =
                3.
        choices: [Low, Medium, High]
        default: Medium
        type: str

   [1mstate[0m   Whether the record should exist or not.
        choices: [present, absent]
        type: str

   systemDescription  Description used by the monitor.
        default: ''
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * The DNS Made Easy service requires that machines
        interacting with the API have the proper time and
        timezone set. Be sure you are within a few seconds of
        actual time by using NTP.
      * This module returns record(s) and monitor(s) in the
        `result' element when `state=present'. These values can
        be be registered and used in your playbooks.
      * Only A records can have a `monitor' or `failover'.
      * To add failover, the `failover', `autoFailover', `port',
        `protocol', `ip1', and `ip2' options are required.
      * To add monitor, the `monitor', `port', `protocol',
        `maxEmails', `systemDescription', and `ip1' options are
        required.
      * The monitor and the failover will share `port',
        `protocol', and `ip1' options.

[1mREQUIREMENTS:[0m  hashlib, hmac


[1mAUTHOR[0m: Brice Burgess (@briceburg)

[1mEXAMPLES:[0m
- name: Fetch my.com domain records
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
  register: response

- name: Create a record
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1

- name: Update the previously created record
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_value: 192.0.2.23

- name: Fetch a specific record
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
  register: response

- name: Delete a record
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    record_type: A
    state: absent
    record_name: test

- name: Add a failover
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1
    failover: true
    ip1: 127.0.0.2
    ip2: 127.0.0.3

- name: Add a failover
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1
    failover: true
    ip1: 127.0.0.2
    ip2: 127.0.0.3
    ip3: 127.0.0.4
    ip4: 127.0.0.5
    ip5: 127.0.0.6

- name: Add a monitor
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1
    monitor: true
    ip1: 127.0.0.2
    protocol: HTTP # default
    port: 80 # default
    maxEmails: 1
    systemDescription: Monitor Test A record
    contactList: my contact list

- name: Add a monitor with http options
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1
    monitor: true
    ip1: 127.0.0.2
    protocol: HTTP # default
    port: 80 # default
    maxEmails: 1
    systemDescription: Monitor Test A record
    contactList: 1174 # contact list id
    httpFqdn: http://my.com
    httpFile: example
    httpQueryString: some string

- name: Add a monitor and a failover
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1
    failover: true
    ip1: 127.0.0.2
    ip2: 127.0.0.3
    monitor: true
    protocol: HTTPS
    port: 443
    maxEmails: 1
    systemDescription: monitoring my.com status
    contactList: emergencycontacts

- name: Remove a failover
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1
    failover: false

- name: Remove a monitor
  community.general.dnsmadeeasy:
    account_key: key
    account_secret: secret
    domain: my.com
    state: present
    record_name: test
    record_type: A
    record_value: 127.0.0.1
    monitor: false

