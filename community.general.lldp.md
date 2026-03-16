> MODULE [1mcommunity.general.lldp[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/lldp.py)

  Reads data out of `lldpctl'.

[1mOPTIONS[0m (red indicates it is required):

   multivalues  If lldpctl outputs an attribute multiple time
                represent all values as a list.
        default: false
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
      * Requires `lldpd' running and LLDP enabled on switches.

[1mREQUIREMENTS:[0m  lldpctl


[1mAUTHOR[0m: Andy Hill (@andyhky)

[1mEXAMPLES:[0m
# Retrieve switch/port information
- name: Gather information from LLDP
  community.general.lldp:

- name: Print each switch/port
  ansible.builtin.debug:
    msg: "{{ lldp[item]['chassis']['name'] }} / {{ lldp[item]['port']['ifname'] }}"
  with_items: "{{ lldp.keys() }}"

# TASK: [Print each switch/port] ***********************************************************
# ok: [10.13.0.22] => (item=eth2) => {"item": "eth2", "msg": "switch1.example.com / Gi0/24"}
# ok: [10.13.0.22] => (item=eth1) => {"item": "eth1", "msg": "switch2.example.com / Gi0/3"}
# ok: [10.13.0.22] => (item=eth0) => {"item": "eth0", "msg": "switch3.example.com / Gi0/3"}

