> MODULE [1mcommunity.general.consul_agent_check[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_agent_check.py)

  Allows the addition, modification and deletion of checks in a Consul
  cluster using the agent. For more details on using and configuring
  Checks, see
  https://developer.hashicorp.com/consul/api-docs/agent/check.
  Currently, there is no complete way to retrieve the script, interval
  or TTL metadata for a registered check. Without this metadata it is
  not possible to tell if the data supplied with ansible represents a
  change to a check. As a result this does not attempt to determine
  changes and will always report a changed occurred. An API method is
  planned to supply this metadata so at that stage change management
  will be added.

[1mOPTIONS[0m (red indicates it is required):

   args    Specifies command arguments to run to update the status of
           the check.
           Requires `interval' to be provided.
           Mutually exclusive with `ttl', `tcp' and `http'.
        default: null
        elements: str
        type: list

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   http    Checks can be registered with an HTTP endpoint. This means
           that Consul will check that the http endpoint returns a
           successful HTTP status.
           Requires `interval' to be provided.
           Mutually exclusive with `args', `ttl' and `tcp'.
        default: null
        type: str

   id      Specifies a unique ID for this check on the node. This
           defaults to the `name' parameter, but it may be necessary
           to provide an ID for uniqueness. This value will return in
           the response as "CheckId".
        default: null
        type: str

   interval  The interval at which the service check will be run. This
             is a number with a `s' or `m' suffix to signify the units
             of seconds or minutes, for example `15s' or `1m'. If no
             suffix is supplied `s' will be used by default, for
             example `10' will be `10s'.
             Required if one of the parameters `args', `http', or
             `tcp' is specified.
        default: null
        type: str

   name    Required name for the service check.
        default: null
        type: str

   notes   Notes to attach to check when registering it.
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

   service_id  The ID for the service, must be unique per node. If
               `state=absent', defaults to the service name if
               supplied.
        default: null
        type: str

   state   Whether the check should be present or absent.
        choices: [present, absent]
        default: present
        type: str

   tcp     Checks can be registered with a TCP port. This means that
           Consul will check if the connection attempt to that port is
           successful (that is, the port is currently accepting
           connections). The format is `host:port', for example
           `localhost:80'.
           Requires `interval' to be provided.
           Mutually exclusive with `args', `ttl' and `http'.
        default: null
        type: str

   timeout  A custom HTTP check timeout. The Consul default is 10
            seconds. Similar to the interval this is a number with a
            `s' or `m' suffix to signify the units of seconds or
            minutes, for example `15s' or `1m'. If no suffix is
            supplied `s' will be used by default, for example `10'
            will be `10s'.
        default: null
        type: str

   token   The token to use for authorization.
        default: null
        type: str

   ttl     Checks can be registered with a TTL instead of a `args' and
           `interval' this means that the service will check in with
           the agent before the TTL expires. If it does not the check
           will be considered failed. Required if registering a check
           and the script an interval are missing Similar to the
           interval this is a number with a `s' or `m' suffix to
           signify the units of seconds or minutes, for example `15s'
           or `1m'. If no suffix is supplied `s' will be used by
           default, for example `10' will be `10s'.
           Mutually exclusive with `args', `tcp' and `http'.
        default: null
        type: str

   validate_certs  Whether to verify the TLS certificate of the Consul
                   agent.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - The result is the object as it is defined in the module options and not the object
          structure of the Consul API. For a better overview of what the object structure
          looks like, take a look at https://developer.hashicorp.com/consul/api-docs/agent/check#list-checks.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - In check mode the diff will show the object as it is defined in the module options
          and not the object structure of the Consul API.
        support: partial

        [4maction_group:[0m
        description: Use `group/community.general.consul' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.consul
        support: full

[1mAUTHOR[0m: Michael Ilg (@Ilgmi)

[1mEXAMPLES:[0m
- name: Register tcp check for service 'nginx'
  community.general.consul_agent_check:
    name: nginx_tcp_check
    service_id: nginx
    interval: 60s
    tcp: localhost:80
    notes: "Nginx Check"

- name: Register http check for service 'nginx'
  community.general.consul_agent_check:
    name: nginx_http_check
    service_id: nginx
    interval: 60s
    http: http://localhost:80/status
    notes: "Nginx Check"

- name: Remove check for service 'nginx'
  community.general.consul_agent_check:
    state: absent
    id: nginx_http_check
    service_id: "{{ nginx_service.ID }}"

[1mRETURN VALUES:[0m

   check   The check as returned by the Consul HTTP API.
        returned: always
        sample:
          CheckID: nginx_check
          Interval: 30s
          Notes: Nginx Check
          ServiceID: nginx
          Type: http
        type: dict

   operation  The operation performed.
        returned: changed
        sample: update
        type: str

