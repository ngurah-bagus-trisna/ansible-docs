> MODULE [1mcommunity.general.oneandone_server[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneandone_server.py)

  Create, destroy, update, start, stop, and reboot a 1&1 Host server.
  When the server is created it can optionally wait for it to be
  'running' before returning.

[1mOPTIONS[0m (red indicates it is required):

   api_url  Custom API URL. Overrides the `ONEANDONE_API_URL'
            environment variable.
        default: null
        type: str

   appliance  The operating system name or ID for the server. It is
              required only for 'present' state.
        default: null
        type: str

   auth_token  Authenticating API token provided by 1&1. Overrides the
               `ONEANDONE_AUTH_TOKEN' environment variable.
        default: null
        type: str

   auto_increment  When creating multiple servers at once, whether to
                   differentiate hostnames by appending a count after
                   them or substituting the count where there is a
                   %02d or %03d in the hostname string.
        default: true
        type: bool

   cores_per_processor  The number of cores per processor. It must be
                        provided with `vcore', `ram', and `hdds'
                        parameters.
        default: null
        type: int

   count   The number of servers to create.
        default: 1
        type: int

   datacenter  The datacenter location.
        choices: [US, ES, DE, GB]
        default: US
        type: str

   description  The description of the server.
        default: null
        type: str

   firewall_policy  The firewall policy name or ID.
        default: null
        type: str

   fixed_instance_size  The instance size name or ID of the server. It
                        is required only for 'present' state, and it
                        is mutually exclusive with vcore,
                        cores_per_processor, ram, and hdds parameters.
                        The available choices are: `S', `M', `L',
                        `XL', `XXL', `3XL', `4XL', `5XL'.
        default: null
        type: str

   hdds    A list of hard disks with nested `hdds[].size' and
           `hdds[].is_main' properties. It must be provided with
           `vcore', `cores_per_processor', and `ram' parameters.
        default: null
        elements: dict
        type: list

   hostname  The hostname or ID of the server. Only used when state is
             'present'.
        default: null
        type: str

   load_balancer  The load balancer name or ID.
        default: null
        type: str

   monitoring_policy  The monitoring policy name or ID.
        default: null
        type: str

   private_network  The private network name or ID.
        default: null
        type: str

   ram     The amount of RAM memory. It must be provided with with
           `vcore', `cores_per_processor', and `hdds' parameters.
        default: null
        type: float

   server  Server identifier (ID or hostname). It is required for all
           states except 'running' and 'present'.
        default: null
        type: str

   server_type  The type of server to be built.
        choices: [cloud, baremetal, k8s_node]
        default: cloud
        type: str

   ssh_key  User's public SSH key (contents, not path).
        default: null
        type: raw

   state   Define a server's state to create, remove, start or stop
           it.
        choices: [present, absent, running, stopped]
        default: present
        type: str

   vcore   The total number of processors. It must be provided with
           `cores_per_processor', `ram', and `hdds' parameters.
        default: null
        type: int

   wait    Wait for the server to be in state 'running' before
           returning. Also used for delete operation (set to `false'
           if you do not want to wait for each individual server to be
           deleted before moving on with other tasks).
        default: true
        type: bool

   wait_interval  Defines the number of seconds to wait when using the
                  wait_for methods.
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
- name: Create three servers and enumerate their names
  community.general.oneandone_server:
    auth_token: oneandone_private_api_key
    hostname: node%02d
    fixed_instance_size: XL
    datacenter: US
    appliance: C5A349786169F140BCBC335675014C08
    auto_increment: true
    count: 3

- name: Create three servers, passing in an ssh_key
  community.general.oneandone_server:
    auth_token: oneandone_private_api_key
    hostname: node%02d
    vcore: 2
    cores_per_processor: 4
    ram: 8.0
    hdds:
      - size: 50
        is_main: false
    datacenter: ES
    appliance: C5A349786169F140BCBC335675014C08
    count: 3
    wait: true
    wait_timeout: 600
    wait_interval: 10
    ssh_key: SSH_PUBLIC_KEY

- name: Removing server
  community.general.oneandone_server:
    auth_token: oneandone_private_api_key
    state: absent
    server: 'node01'

- name: Starting server
  community.general.oneandone_server:
    auth_token: oneandone_private_api_key
    state: running
    server: 'node01'

- name: Stopping server
  community.general.oneandone_server:
    auth_token: oneandone_private_api_key
    state: stopped
    server: 'node01'

[1mRETURN VALUES:[0m

   servers  Information about each server that was processed.
        returned: always
        sample: [{hostname: my-server, id: server-id}]
        type: list

