> MODULE [1mcommunity.general.nsupdate[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nsupdate.py)

  Create, update and remove DNS records using DDNS updates.

[1mOPTIONS[0m (red indicates it is required):

   key_algorithm  Specify key algorithm used by `key_secret'.
        choices: [HMAC-MD5.SIG-ALG.REG.INT, hmac-md5, hmac-sha1, hmac-sha224, hmac-sha256, hmac-sha384,
          hmac-sha512]
        default: hmac-md5
        type: str

   key_name  Use TSIG key name to authenticate against DNS `server'.
        default: null
        type: str

   key_secret  Use TSIG key secret, associated with `key_name', to
               authenticate against `server'.
        default: null
        type: str

   port    Use this TCP port when connecting to `server'.
        default: 53
        type: int

   protocol  Sets the transport protocol (TCP or UDP). TCP is the
             recommended and a more robust option.
        choices: [tcp, udp]
        default: tcp
        type: str

   [1mrecord[0m  Sets the DNS record to modify. When zone is omitted this
           has to be absolute (ending with a dot).
        type: str

   [1mserver[0m  Apply DNS modification on this server, specified by IPv4 or
           IPv6 address.
        type: str

   state   Manage DNS record.
        choices: [present, absent]
        default: present
        type: str

   ttl     Sets the record TTL.
        default: 3600
        type: int

   type    Sets the record type.
        default: A
        type: str

   value   Sets the record value.
        default: null
        elements: str
        type: list

   zone    DNS record will be modified on this `zone'.
           When omitted DNS will be queried to attempt finding the
           correct zone.
        default: null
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

[1mREQUIREMENTS:[0m  dnspython


[1mAUTHOR[0m: Loic Blot (@nerzhul)

[1mEXAMPLES:[0m
- name: Add or modify ansible.example.org A to 192.168.1.1"
  community.general.nsupdate:
    key_name: "nsupdate"
    key_secret: "+bFQtBCta7j2vWkjPkAFtgA=="
    server: "10.1.1.1"
    zone: "example.org"
    record: "ansible"
    value: "192.168.1.1"

- name: Add or modify ansible.example.org A to 192.168.1.1, 192.168.1.2 and 192.168.1.3"
  community.general.nsupdate:
    key_name: "nsupdate"
    key_secret: "+bFQtBCta7j2vWkjPkAFtgA=="
    server: "10.1.1.1"
    zone: "example.org"
    record: "ansible"
    value: ["192.168.1.1", "192.168.1.2", "192.168.1.3"]

- name: Remove puppet.example.org CNAME
  community.general.nsupdate:
    key_name: "nsupdate"
    key_secret: "+bFQtBCta7j2vWkjPkAFtgA=="
    server: "10.1.1.1"
    zone: "example.org"
    record: "puppet"
    type: "CNAME"
    state: absent

- name: Add 1.1.168.192.in-addr.arpa. PTR for ansible.example.org
  community.general.nsupdate:
    key_name: "nsupdate"
    key_secret: "+bFQtBCta7j2vWkjPkAFtgA=="
    server: "10.1.1.1"
    record: "1.1.168.192.in-addr.arpa."
    type: "PTR"
    value: "ansible.example.org."
    state: present

- name: Remove 1.1.168.192.in-addr.arpa. PTR
  community.general.nsupdate:
    key_name: "nsupdate"
    key_secret: "+bFQtBCta7j2vWkjPkAFtgA=="
    server: "10.1.1.1"
    record: "1.1.168.192.in-addr.arpa."
    type: "PTR"
    state: absent

[1mRETURN VALUES:[0m

   changed  If module has modified record.
        returned: success
        type: str

   dns_rc  `dnspython' return code.
        returned: always
        sample: 4
        type: int

   dns_rc_str  `dnspython' return code (string representation).
        returned: always
        sample: REFUSED
        type: str

   record  DNS record.
        returned: success
        sample: ansible
        type: str

   ttl     DNS record TTL.
        returned: success
        sample: 86400
        type: int

   type    DNS record type.
        returned: success
        sample: CNAME
        type: str

   value   DNS record value(s).
        returned: success
        sample: 192.168.1.1
        type: list

   zone    DNS record zone.
        returned: success
        sample: example.org.
        type: str

