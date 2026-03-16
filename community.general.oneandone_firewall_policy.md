> MODULE [1mcommunity.general.oneandone_firewall_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneandone_firewall_policy.py)

  Create, remove, reconfigure, update firewall policies. This module
  has a dependency on 1and1 >= 1.0.

[1mOPTIONS[0m (red indicates it is required):

   add_rules  A list of rules that will be added to an existing
              firewall policy. It is syntax is the same as the one
              used for rules parameter. Used in combination with
              update state.
        default: []
        elements: dict
        type: list

   add_server_ips  A list of server identifiers (id or name) to be
                   assigned to a firewall policy. Used in combination
                   with update state.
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

   description  Firewall policy description. maxLength=256.
        default: null
        type: str

   firewall_policy  The identifier (id or name) of the firewall policy
                    used with update state.
        default: null
        type: str

   name    Firewall policy name used with present state. Used as
           identifier (id or name) when used with absent state.
           maxLength=128.
        default: null
        type: str

   remove_rules  A list of rule IDs that will be removed from an
                 existing firewall policy. Used in combination with
                 update state.
        default: []
        elements: str
        type: list

   remove_server_ips  A list of server IP IDs to be unassigned from a
                      firewall policy. Used in combination with update
                      state.
        default: []
        elements: str
        type: list

   rules   A list of rules that will be set for the firewall policy.
           Each rule must contain protocol parameter, in addition to
           three optional parameters (port_from, port_to, and source).
        default: []
        elements: dict
        type: list

   state   Define a firewall policy state to create, remove, or
           update.
        choices: [present, absent, update]
        default: present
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
- name: Create a firewall policy
  community.general.oneandone_firewall_policy:
    auth_token: oneandone_private_api_key
    name: ansible-firewall-policy
    description: Testing creation of firewall policies with ansible
    rules:
      - protocol: TCP
        port_from: 80
        port_to: 80
        source: 0.0.0.0
    wait: true
    wait_timeout: 500

- name: Destroy a firewall policy
  community.general.oneandone_firewall_policy:
    auth_token: oneandone_private_api_key
    state: absent
    name: ansible-firewall-policy

- name: Update a firewall policy
  community.general.oneandone_firewall_policy:
    auth_token: oneandone_private_api_key
    state: update
    firewall_policy: ansible-firewall-policy
    name: ansible-firewall-policy-updated
    description: Testing creation of firewall policies with ansible - updated

- name: Add server to a firewall policy
  community.general.oneandone_firewall_policy:
    auth_token: oneandone_private_api_key
    firewall_policy: ansible-firewall-policy-updated
    add_server_ips:
      - server_identifier (id or name)
      - server_identifier #2 (id or name)
    wait: true
    wait_timeout: 500
    state: update

- name: Remove server from a firewall policy
  community.general.oneandone_firewall_policy:
    auth_token: oneandone_private_api_key
    firewall_policy: ansible-firewall-policy-updated
    remove_server_ips:
      - B2504878540DBC5F7634EB00A07C1EBD (server's IP id)
    wait: true
    wait_timeout: 500
    state: update

- name: Add rules to a firewall policy
  community.general.oneandone_firewall_policy:
    auth_token: oneandone_private_api_key
    firewall_policy: ansible-firewall-policy-updated
    description: Adding rules to an existing firewall policy
    add_rules:
      - protocol: TCP
        port_from: 70
        port_to: 70
        source: 0.0.0.0
      - protocol: TCP
        port_from: 60
        port_to: 60
        source: 0.0.0.0
    wait: true
    wait_timeout: 500
    state: update

- name: Remove rules from a firewall policy
  community.general.oneandone_firewall_policy:
    auth_token: oneandone_private_api_key
    firewall_policy: ansible-firewall-policy-updated
    remove_rules:
      - rule_id #1
      - rule_id #2
      - '...'
    wait: true
    wait_timeout: 500
    state: update

[1mRETURN VALUES:[0m

   firewall_policy  Information about the firewall policy that was
                    processed.
        returned: always
        sample: '{"id": "92B74394A397ECC3359825C1656D67A6", "name": "Default Policy"}'
        type: dict

