> MODULE [1mcommunity.general.oneandone_load_balancer[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneandone_load_balancer.py)

  Create, remove, update load balancers. This module has a dependency
  on 1and1 >= 1.0.

[1mOPTIONS[0m (red indicates it is required):

   add_rules  A list of rules that will be added to an existing load
              balancer. It is syntax is the same as the one used for
              rules parameter. Used in combination with
              `state=update'.
        default: []
        elements: dict
        type: list

   add_server_ips  A list of server identifiers (id or name) to be
                   assigned to a load balancer. Used in combination
                   with `state=update'.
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

   datacenter  ID or country code of the datacenter where the load
               balancer will be created.
               If not specified, it defaults to `US'.
        choices: [US, ES, DE, GB]
        default: null
        type: str

   description  Description of the load balancer. maxLength=256.
        default: null
        type: str

   health_check_interval  Health check period in seconds. minimum=5,
                          maximum=300, multipleOf=1.
        default: null
        type: str

   health_check_parse  Regular expression to check. Required for HTTP
                       health check. maxLength=64.
        default: null
        type: str

   health_check_path  URL to call for checking. Required for HTTP
                      health check. maxLength=1000.
        default: null
        type: str

   health_check_test  Type of the health check. At the moment, HTTP is
                      not allowed.
        choices: [NONE, TCP, HTTP, ICMP]
        default: null
        type: str

   load_balancer  The identifier (id or name) of the load balancer
                  used with update state.
        default: null
        type: str

   method  Balancing procedure.
        choices: [ROUND_ROBIN, LEAST_CONNECTIONS]
        default: null
        type: str

   name    Load balancer name used with present state. Used as
           identifier (ID or name) when used with absent state.
           maxLength=128.
        default: null
        type: str

   persistence  Persistence.
        default: null
        type: bool

   persistence_time  Persistence time in seconds. Required if
                     persistence is enabled. minimum=30, maximum=1200,
                     multipleOf=1.
        default: null
        type: str

   remove_rules  A list of rule IDs that will be removed from an
                 existing load balancer. Used in combination with
                 `state=update'.
        default: []
        elements: str
        type: list

   remove_server_ips  A list of server IP IDs to be unassigned from a
                      load balancer. Used in combination with
                      `state=update'.
        default: []
        elements: str
        type: list

   rules   A list of rule objects that will be set for the load
           balancer. Each rule must contain protocol, port_balancer,
           and port_server parameters, in addition to source
           parameter, which is optional.
        default: []
        elements: dict
        type: list

   state   Define a load balancer state to create, remove, or update.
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
- name: Create a load balancer
  community.general.oneandone_load_balancer:
    auth_token: oneandone_private_api_key
    name: ansible load balancer
    description: Testing creation of load balancer with ansible
    health_check_test: TCP
    health_check_interval: 40
    persistence: true
    persistence_time: 1200
    method: ROUND_ROBIN
    datacenter: US
    rules:
      - protocol: TCP
        port_balancer: 80
        port_server: 80
        source: 0.0.0.0
    wait: true
    wait_timeout: 500

- name: Destroy a load balancer
  community.general.oneandone_load_balancer:
    auth_token: oneandone_private_api_key
    name: ansible load balancer
    wait: true
    wait_timeout: 500
    state: absent

- name: Update a load balancer
  community.general.oneandone_load_balancer:
    auth_token: oneandone_private_api_key
    load_balancer: ansible load balancer
    name: ansible load balancer updated
    description: Testing the update of a load balancer with ansible
    wait: true
    wait_timeout: 500
    state: update

- name: Add server to a load balancer
  community.general.oneandone_load_balancer:
    auth_token: oneandone_private_api_key
    load_balancer: ansible load balancer updated
    description: Adding server to a load balancer with ansible
    add_server_ips:
      - server identifier (id or name)
    wait: true
    wait_timeout: 500
    state: update

- name: Remove server from a load balancer
  community.general.oneandone_load_balancer:
    auth_token: oneandone_private_api_key
    load_balancer: ansible load balancer updated
    description: Removing server from a load balancer with ansible
    remove_server_ips:
      - B2504878540DBC5F7634EB00A07C1EBD (server's ip id)
    wait: true
    wait_timeout: 500
    state: update

- name: Add rules to a load balancer
  community.general.oneandone_load_balancer:
    auth_token: oneandone_private_api_key
    load_balancer: ansible load balancer updated
    description: Adding rules to a load balancer with ansible
    add_rules:
      - protocol: TCP
        port_balancer: 70
        port_server: 70
        source: 0.0.0.0
      - protocol: TCP
        port_balancer: 60
        port_server: 60
        source: 0.0.0.0
    wait: true
    wait_timeout: 500
    state: update

- name: Remove rules from a load balancer
  community.general.oneandone_load_balancer:
    auth_token: oneandone_private_api_key
    load_balancer: ansible load balancer updated
    description: Adding rules to a load balancer with ansible
    remove_rules:
      - rule_id #1
      - rule_id #2
      - '...'
    wait: true
    wait_timeout: 500
    state: update

[1mRETURN VALUES:[0m

   load_balancer  Information about the load balancer that was
                  processed.
        returned: always
        sample: '{"id": "92B74394A397ECC3359825C1656D67A6", "name": "Default Balancer"}'
        type: dict

