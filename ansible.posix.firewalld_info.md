> MODULE [1mansible.posix.firewalld_info[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/firewalld_info.py)

  This module gathers information about firewalld rules.

[1mOPTIONS[0m (red indicates it is required):

   active_zones  Gather information about active zones.
        default: false
        type: bool

   zones   Gather information about specific zones.
           If only works if `active_zones' is set to `false'.
        default: null
        elements: str
        type: list

[1mREQUIREMENTS:[0m  firewalld >= 0.2.11, python-firewall, python-dbus


[1mAUTHOR[0m: Hideki Saito (@saito-hideki)

[1mEXAMPLES:[0m
- name: Gather information about active zones
  ansible.posix.firewalld_info:
    active_zones: true
  register: result

- name: Print default zone for debugging
  ansible.builtin.debug:
    var: result.firewalld_info.default_zone

- name: Gather information about specific zones
  ansible.posix.firewalld_info:
    zones:
      - public
      - external
      - internal
  register: result

[1mRETURN VALUES:[0m

   active_zones  Gather active zones only if turn it `true'.
        returned: success
        sample: false
        type: bool

   collected_zones  A list of collected zones.
        returned: success
        sample: [external, internal]
        type: list

   firewalld_info  Returns various information about firewalld
                   configuration.
        returned: success
        type: complex
        contains:

           default_zone  The zone name of default zone.
          returned: success
          sample: public
          type: str

           version  The version information of firewalld.
          returned: success
          sample: 0.8.2
          type: str

           zones  A dict of zones to gather information.
          returned: success
          type: complex
          contains:

             zone  The zone name registered in firewalld.
            returned: success
            sample: external
            type: complex
            contains:

               forward  The network interface forwarding.
                        This parameter supports on python-firewall
                        0.9.0(or later) and is not collected in
                        earlier versions.
              returned: success
              sample: false
              type: bool

               forward_ports  A list of forwarding port pair with
                              protocol.
              returned: success
              sample: [icmp, ipv6-icmp]
              type: list

               icmp_block_inversion  The ICMP block inversion to block
                                     all ICMP requests.
              returned: success
              sample: false
              type: bool

               icmp_blocks  A list of blocking icmp protocol.
              returned: success
              sample: [echo-request]
              type: list

               interfaces  A list of network interfaces.
              returned: success
              sample: [eth0, eth1]
              type: list

               masquerade  The network interface masquerading.
              returned: success
              sample: false
              type: bool

               ports  A list of network port with protocol.
              returned: success
              sample: [['22', tcp], ['80', tcp]]
              type: list

               protocols  A list of network protocol.
              returned: success
              sample: [icmp, ipv6-icmp]
              type: list

               rich_rules  A list of rich language rule.
              returned: success
              sample: [rule protocol value="icmp" reject, rule priority="32767" reject]
              type: list

               services  A list of network services.
              returned: success
              sample: [dhcp, dns, ssh]
              type: list

               source_ports  A list of network source port with
                             protocol.
              returned: success
              sample: [['30000', tcp], ['30001', tcp]]
              type: list

               sources  A list of source network address.
              returned: success
              sample: [172.16.30.0/24, 172.16.31.0/24]
              type: list

               target  A list of services in the zone.
              returned: success
              sample: ACCEPT
              type: str

   undefined_zones  A list of undefined zones in `zones' option.
                    `undefined_zones' will be ignored for gathering
                    process.
        returned: success
        sample: [foo, bar]
        type: list

