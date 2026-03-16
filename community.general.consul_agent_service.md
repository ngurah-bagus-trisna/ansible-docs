> MODULE [1mcommunity.general.consul_agent_service[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_agent_service.py)

  Allows the addition, modification and deletion of services in a
  Consul cluster using the agent.
  There are currently no plans to create services and checks in one.
  This is because the Consul API does not provide checks for a service
  and the checks themselves do not match the module parameters.
  Therefore, only a service without checks can be created in this
  module.

[1mOPTIONS[0m (red indicates it is required):

   address  The address to advertise that the service will be
            listening on. This value will be passed as the `address'
            parameter to Consul's `/v1/agent/service/register' API
            method, so refer to the Consul API documentation for
            further details.
        default: null
        type: str

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   enable_tag_override  Specifies to disable the anti-entropy feature
                        for this service's tags. If
                        `EnableTagOverride' is set to true then
                        external agents can update this service in the
                        catalog and modify the tags.
        default: false
        type: bool

   host    Host of the Consul agent.
        default: localhost
        type: str

   id      Specifies a unique ID for this service. This must be unique
           per agent. This defaults to the `name' parameter if not
           provided. If `state=absent', defaults to the service name
           if supplied.
        default: null
        type: str

   meta    Optional meta data used for filtering. For keys, the
           characters `A-Z', `a-z', `0-9', `_', `-' are allowed. Not
           allowed characters are replaced with underscores.
        default: null
        type: dict

   name    Unique name for the service on a node, must be unique per
           node, required if registering a service.
        default: null
        type: str

   port    The port on which the consul agent is running.
        default: 8500
        type: int

   scheme  The protocol scheme on which the Consul agent is running.
           Defaults to `http' and can be set to `https' for secure
           connections.
        default: http
        type: str

   service_port  The port on which the service is listening. Can
                 optionally be supplied for registration of a service,
                 that is if `name' or `id' is set.
        default: null
        type: int

   state   Whether the service should be present or absent.
        choices: [present, absent]
        default: present
        type: str

   tags    Tags that will be attached to the service registration.
        default: null
        elements: str
        type: list

   token   The token to use for authorization.
        default: null
        type: str

   validate_certs  Whether to verify the TLS certificate of the Consul
                   agent.
        default: true
        type: bool

   weights  Specifies weights for the service.
        default:
          passing: 1
          warning: 1
        type: dict
        suboptions:

           passing  Weights for passing.
          default: 1
          type: int

           warning  Weights for warning.
          default: 1
          type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - In check mode the diff will miss operational attributes.
        support: partial

        [4maction_group:[0m
        description: Use `group/community.general.consul' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.consul
        support: full

[1mAUTHOR[0m: Michael Ilg (@Ilgmi)

[1mEXAMPLES:[0m
- name: Register nginx service with the local Consul agent
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    name: nginx
    service_port: 80

- name: Register nginx with a tcp check
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    name: nginx
    service_port: 80

- name: Register nginx with an http check
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    name: nginx
    service_port: 80

- name: Register external service nginx available at 10.1.5.23
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    name: nginx
    service_port: 80
    address: 10.1.5.23

- name: Register nginx with some service tags
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    name: nginx
    service_port: 80
    tags:
      - prod
      - webservers

- name: Register nginx with some service meta
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    name: nginx
    service_port: 80
    meta:
      nginx_version: 1.25.3

- name: Remove nginx service
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    service_id: nginx
    state: absent

- name: Register celery worker service
  community.general.consul_agent_service:
    host: consul1.example.com
    token: some_management_acl
    name: celery-worker
    tags:
      - prod
      - worker

[1mRETURN VALUES:[0m

   operation  The operation performed.
        returned: changed
        sample: update
        type: str

   service  The service as returned by the Consul HTTP API.
        returned: always
        sample:
          Address: localhost
          ContentHash: 61a245cd985261ac
          Datacenter: dc1
          EnableTagOverride: false
          ID: nginx
          Meta:
          - nginx_version: 1.23.3
          Port: 80
          Service: nginx
          Tags:
          - http
          Weights:
            Passing: 1
            Warning: 1
        type: dict

