> MODULE [1mcommunity.general.snmp_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/snmp_facts.py)

  Retrieve facts for a device using SNMP, the facts will be inserted
  to the `ansible_facts' key.

[1mOPTIONS[0m (red indicates it is required):

   authkey  Authentication key.
            Required `version=v3'.
        default: null
        type: str

   community  The SNMP community string, required if `version' is `v2'
              or `v2c'.
        default: null
        type: str

   [1mhost[0m    Set to target SNMP server (normally `{{ inventory_hostname
           }}').
        type: str

   integrity  Hashing algorithm.
              Required if `version=v3'.
        choices: [md5, sha]
        default: null
        type: str

   level   Authentication level.
           Required if `version=v3'.
        choices: [authNoPriv, authPriv]
        default: null
        type: str

   privacy  Encryption algorithm.
            Required if `level=authPriv'.
        choices: [aes, des]
        default: null
        type: str

   privkey  Encryption key.
            Required if `level=authPriv'.
        default: null
        type: str

   retries  Maximum number of request retries, 0 retries means just a
            single request.
        default: null
        type: int

   timeout  Response timeout in seconds.
        default: null
        type: int

   username  Username for SNMPv3.
             Required if `version=v3'.
        default: null
        type: str

   [1mversion[0m  SNMP Version to use, `v2', `v2c' or `v3'.
        choices: [v2, v2c, v3]
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full
        version_added: 3.3.0
        version_added_collection: community.general

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts.
        support: full

[1mREQUIREMENTS:[0m  pysnmp


[1mAUTHOR[0m: Patrick Ogenstad (@ogenstad)

[1mEXAMPLES:[0m
- name: Gather facts with SNMP version 2
  community.general.snmp_facts:
    host: '{{ inventory_hostname }}'
    version: v2c
    community: public
  delegate_to: local

- name: Gather facts using SNMP version 3
  community.general.snmp_facts:
    host: '{{ inventory_hostname }}'
    version: v3
    level: authPriv
    integrity: sha
    privacy: aes
    username: snmp-user
    authkey: abc12345
    privkey: def6789
  delegate_to: localhost

[1mRETURN VALUES:[0m

   ansible_all_ipv4_addresses  List of all IPv4 addresses.
        returned: success
        sample: [127.0.0.1, 172.17.0.1]
        type: list

   ansible_interfaces  Dictionary of each network interface and its
                       metadata.
        returned: success
        sample:
          '1':
            adminstatus: up
            description: ''
            ifindex: '1'
            ipv4:
            - address: 127.0.0.1
              netmask: 255.0.0.0
            mac: ''
            mtu: '65536'
            name: lo
            operstatus: up
            speed: '65536'
          '2':
            adminstatus: up
            description: ''
            ifindex: '2'
            ipv4:
            - address: 192.168.213.128
              netmask: 255.255.255.0
            mac: 000a305a52a1
            mtu: '1500'
            name: Intel Corporation 82545EM Gigabit Ethernet Controller (Copper)
            operstatus: up
            speed: '1500'
        type: dict

   ansible_syscontact  The textual identification of the contact
                       person for this managed node, together with
                       information on how to contact this person.
        returned: success
        sample: Me <me@example.org>
        type: str

   ansible_sysdescr  A textual description of the entity.
        returned: success
        sample: Linux ubuntu-user 4.4.0-93-generic
        type: str

   ansible_syslocation  The physical location of this node (for
                        example, `telephone closet, 3rd floor').
        returned: success
        sample: Sitting on the Dock of the Bay
        type: str

   ansible_sysname  An administratively-assigned name for this managed
                    node.
        returned: success
        sample: ubuntu-user
        type: str

   ansible_sysobjectid  The vendor's authoritative identification of
                        the network management subsystem contained in
                        the entity.
        returned: success
        sample: 1.3.6.1.4.1.8072.3.2.10
        type: str

   ansible_sysuptime  The time (in hundredths of a second) since the
                      network management portion of the system was
                      last re-initialized.
        returned: success
        sample: 42388
        type: int

