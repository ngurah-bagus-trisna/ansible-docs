> MODULE [1mcommunity.general.oneandone_private_network[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneandone_private_network.py)

  Create, remove, reconfigure, update a private network. This module
  has a dependency on 1and1 >= 1.0.

[1mOPTIONS[0m (red indicates it is required):

   add_members  List of server identifiers (name or id) to be added to
                the private network.
        default: []
        elements: str
        type: list

   api_url  Custom API URL. Overrides the `ONEANDONE_API_URL'
            environment variable.
        default: null
        type: str

   auth_token  Authenticating API token provided by 1&1.
        default: null
        type: str

   datacenter  The identifier of the datacenter where the private
               network will be created.
        choices: [US, ES, DE, GB]
        default: null
        type: str

   description  Set a description for the network.
        default: null
        type: str

   name    Private network name used with present state. Used as
           identifier (id or name) when used with absent state.
        default: null
        type: str

   network_address  Set a private network space, for example
                    `192.168.1.0'.
        default: null
        type: str

   private_network  The identifier (id or name) of the network used
                    with update state.
        default: null
        type: str

   remove_members  List of server identifiers (name or id) to be
                   removed from the private network.
        default: []
        elements: str
        type: list

   state   Define a network's state to create, remove, or update.
        choices: [present, absent, update]
        default: present
        type: str

   subnet_mask  Set the netmask for the private network, for example
                `255.255.255.0'.
        default: null
        type: str

   wait    Wait for the instance to be in state 'running' before
           returning.
        default: true
        type: bool

   wait_interval  Defines the number of seconds to wait when using the
                  _wait_for methods.
        default: 5
        type: int

   wait_timeout  How long before wait gives up, in seconds.
        default: 600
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

[1mREQUIREMENTS:[0m  1and1


[1mAUTHOR[0m: Amel Ajdinovic (@aajdinov), Ethan Devenport (@edevenport)

[1mEXAMPLES:[0m
- name: Create a private network
  community.general.oneandone_private_network:
    auth_token: oneandone_private_api_key
    name: backup_network
    description: Testing creation of a private network with ansible
    network_address: 70.35.193.100
    subnet_mask: 255.0.0.0
    datacenter: US

- name: Destroy a private network
  community.general.oneandone_private_network:
    auth_token: oneandone_private_api_key
    state: absent
    name: backup_network

- name: Modify the private network
  community.general.oneandone_private_network:
    auth_token: oneandone_private_api_key
    state: update
    private_network: backup_network
    network_address: 192.168.2.0
    subnet_mask: 255.255.255.0

- name: Add members to the private network
  community.general.oneandone_private_network:
    auth_token: oneandone_private_api_key
    state: update
    private_network: backup_network
    add_members:
      - server identifier (id or name)

- name: Remove members from the private network
  community.general.oneandone_private_network:
    auth_token: oneandone_private_api_key
    state: update
    private_network: backup_network
    remove_members:
      - server identifier (id or name)

[1mRETURN VALUES:[0m

   private_network  Information about the private network.
        returned: always
        sample: '{"name": "backup_network", "id": "55726DEDA20C99CF6F2AF8F18CAC9963"}'
        type: dict

