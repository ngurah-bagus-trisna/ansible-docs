> MODULE [1mcommunity.general.one_vnet[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/one_vnet.py)

  Manages virtual networks in OpenNebula.

[1mOPTIONS[0m (red indicates it is required):

   api_password  The password or token for XMLRPC authentication.
                 If not specified then the value of the `ONE_PASSWORD'
                 environment variable, if any, is used.
        aliases: [api_token]
        default: null
        type: str

   api_url  The ENDPOINT URL of the XMLRPC server.
            If not specified then the value of the `ONE_URL'
            environment variable, if any, is used.
        aliases: [api_endpoint]
        default: null
        type: str

   api_username  The name of the user for XMLRPC authentication.
                 If not specified then the value of the `ONE_USERNAME'
                 environment variable, if any, is used.
        default: null
        type: str

   id      A `id' of the network you would like to manage.
           If not set then a new network will be created with the
           given `name'.
        default: null
        type: int

   name    A `name' of the network you would like to manage. If a
           network with the given name does not exist it will be
           created, otherwise it will be managed by this module.
        default: null
        type: str

   state   `present' - state that is used to manage the network.
           `absent' - delete the network.
        choices: [present, absent]
        default: present
        type: str

   template  A string containing the network template contents.
        default: null
        type: str

   validate_certs  Whether to validate the TLS/SSL certificates or
                   not.
                   This parameter is ignored if `PYTHONHTTPSVERIFY'
                   environment variable is used.
        default: true
        type: bool

   wait_timeout  Time to wait for the desired state to be reached
                 before timeout, in seconds.
        default: 300
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - Note that check mode always returns `changed=true' for existing networks, even
          if the network would not actually change.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  pyone


[1mAUTHOR[0m: Alexander Bakanovskii (@abakanovskii)

[1mEXAMPLES:[0m
- name: Make sure the network is present by ID
  community.general.one_vnet:
    id: 0
    state: present
  register: result

- name: Make sure the network is present by name
  community.general.one_vnet:
    name: opennebula-bridge
    state: present
  register: result

- name: Create a new or update an existing network
  community.general.one_vnet:
    name: bridge-network
    template: |
      VN_MAD  = "bridge"
      BRIDGE  = "br0"
      BRIDGE_TYPE  = "linux"
      AR=[
        TYPE  = "IP4",
        IP    = 192.0.2.50,
        SIZE  = "20"
      ]
      DNS     = 192.0.2.1
      GATEWAY = 192.0.2.1

- name: Delete the network by ID
  community.general.one_vnet:
    id: 0
    state: absent

[1mRETURN VALUES:[0m

   ar_pool  The network's list of ar_pool.
        returned: when `state=present'
        sample: [{ar_id: 0, ip: 192.0.2.1, mac: '6c:1e:46:01:cd:d1', size: 20, type: IP4}, {allocated: 0,
            ar_id: 1, ip: 198.51.100.1, mac: '5d:9b:c0:9e:f6:e5', size: 20, type: IP4}]
        type: list

   bridge  The network's bridge interface.
        returned: when `state=present'
        sample: br0
        type: str

   bridge_type  The network's bridge type.
        returned: when `state=present'
        sample: linux
        type: str

   clusters  The network's clusters.
        returned: when `state=present'
        sample: [0, 100]
        type: list

   group_id  The network's group ID.
        returned: when `state=present'
        sample: 1
        type: int

   group_name  The network's group name.
        returned: when `state=present'
        sample: one-users
        type: str

   id      The network ID.
        returned: when `state=present'
        sample: 153
        type: int

   name    The network name.
        returned: when `state=present'
        sample: app1
        type: str

   outer_vlan_id  The network's outer VLAN tag.
        returned: when `state=present'
        sample: 1000
        type: int

   owner_id  The network's owner ID.
        returned: when `state=present'
        sample: 143
        type: int

   owner_name  The network's owner name.
        returned: when `state=present'
        sample: ansible-test
        type: str

   parent_network_id  The network's parent network ID.
        returned: when `state=present'
        sample: 1
        type: int

   permissions  The network's permissions.
        returned: when `state=present'
        sample:
          group_a: 0
          group_m: 0
          group_u: 0
          other_a: 0
          other_m: 0
          other_u: 0
          owner_a: 0
          owner_m: 0
          owner_u: 1
        type: dict
        contains:

           group_a  The network's group ADMIN permissions.
          sample: 0
          type: str

           group_m  The network's group MANAGE permissions.
          sample: 0
          type: str

           group_u  The network's group USAGE permissions.
          sample: 0
          type: str

           other_a  The network's other users ADMIN permissions.
          sample: 0
          type: str

           other_m  The network's other users MANAGE permissions.
          sample: 0
          type: str

           other_u  The network's other users USAGE permissions.
          sample: 0
          type: str

           owner_a  The network's owner ADMIN permissions.
          sample: 0
          type: str

           owner_m  The network's owner MANAGE permissions.
          sample: 0
          type: str

           owner_u  The network's owner USAGE permissions.
          sample: 1
          type: str

   phydev  The network's physical device (NIC).
        returned: when `state=present'
        sample: eth0
        type: str

   template  The parsed network template.
        returned: when `state=present'
        sample:
          BRIDGE: onebr.1000
          BRIDGE_TYPE: linux
          DESCRIPTION: sampletext
          PHYDEV: eth0
          SECURITY_GROUPS: 0
          VLAN_ID: 1000
          VN_MAD: 802.1Q
        type: dict

   user_id  The network's user name.
        returned: when `state=present'
        sample: 1
        type: int

   user_name  The network's user ID.
        returned: when `state=present'
        sample: oneadmin
        type: str

   vlan_id  The network's VLAN tag.
        returned: when `state=present'
        sample: 1000
        type: int

   vn_mad  The network's VN_MAD.
        returned: when `state=present'
        sample: bridge
        type: str

   vrouters  The network's list of virtual routers IDs.
        returned: when `state=present'
        sample: [0, 1]
        type: list

