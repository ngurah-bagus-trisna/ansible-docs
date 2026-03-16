> MODULE [1mcommunity.general.infinity[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/infinity.py)

  Manage Infinity IPAM using REST API.

[1mOPTIONS[0m (red indicates it is required):

   [1maction[0m  Action to perform.
        choices: [add_network, delete_network, get_network, get_network_id, release_ip, release_network,
          reserve_network, reserve_next_available_ip]
        type: str

   ip_address  IP Address for a reservation or a release.
        default: null
        type: str

   network_address  Network address with CIDR format (for example
                    `192.168.310.0').
        default: null
        type: str

   network_family  Network family defined by Infinity, for example
                   `IPv4', `IPv6' and `Dual stack'.
        choices: ['4', '6', dual]
        default: '4'
        type: str

   network_id  Network ID.
        default: null
        type: str

   network_location  The parent network ID for a given network.
        default: -1
        type: int

   network_name  The name of a network.
        default: null
        type: str

   network_size  Network bitmask (for example `255.255.255.220' or
                 CIDR format `/26').
        default: null
        type: str

   network_type  Network type defined by Infinity.
        choices: [lan, shared_lan, supernet]
        default: lan
        type: str

   [1mpassword[0m  Infinity password.
        type: str

   [1mserver_ip[0m  Infinity server_ip with IP address.
        type: str

   [1musername[0m  Username to access Infinity.
             The user must have REST API privileges.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Meirong Liu (@MeganLiu)

[1mEXAMPLES:[0m
- hosts: localhost
  connection: local
  strategy: debug
  tasks:
    - name: Reserve network into Infinity IPAM
      community.general.infinity:
        server_ip: 80.75.107.12
        username: username
        password: password
        action: reserve_network
        network_name: reserve_new_ansible_network
        network_family: 4
        network_type: lan
        network_id: 1201
        network_size: /28
      register: infinity

[1mRETURN VALUES:[0m

   ip_info  When reserve next available IP address from a network, the
            IP address info is returned.
        returned: success
        sample: '{"address": "192.168.10.3", "hostname": "", "FQDN": "", "domainname": "",
          "id": 3229}'
        type: str

   network_id  ID for a given network.
        returned: success
        sample: '1501'
        type: str

   network_info  When reserving a LAN network from a Infinity supernet
                 by providing network_size, the information about the
                 reserved network is returned.
        returned: success
        sample:
          description: null
          network_address: 192.168.10.32/28
          network_family: '4'
          network_id: 3102
          network_location: '3085'
          network_name: '''reserve_new_ansible_network'''
          network_size: null
          network_type: lan
          ranges:
            first_ip: null
            id: 0
            last_ip: null
            name: null
            type: null
        type: str

