> MODULE [1mcommunity.general.consul[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul.py)

  Registers services and checks for an agent with a Consul cluster. A
  service is some process running on the agent node that should be
  advertised by Consul's discovery mechanism. It may optionally supply
  a check definition, a periodic service test to notify the Consul
  cluster of service's health.
  Checks may also be registered per node, for example disk usage, or
  cpu usage and notify the health of the entire node to the cluster.
  Service level checks do not require a check name or ID as these are
  derived by Consul from the Service name and ID respectively by
  appending `service:' Node level checks require a `check_name' and
  optionally a `check_id'.
  Currently, there is no complete way to retrieve the script, interval
  or TTL metadata for a registered check. Without this metadata it is
  not possible to tell if the data supplied with ansible represents a
  change to a check. As a result this does not attempt to determine
  changes and will always report a changed occurred. An API method is
  planned to supply this metadata so at that stage change management
  will be added.
  See http://consul.io for more details.

[1mOPTIONS[0m (red indicates it is required):

   check_host  Host name.
        default: null
        type: str

   check_id  An ID for the service check. If `state=absent', defaults
             to `check_name'. Ignored if part of a service definition.
        default: null
        type: str

   check_name  Name for the service check. Required if standalone,
               ignored if part of service definition.
        default: null
        type: str

   check_node  Node name.
        default: null
        type: str

   host    Host of the Consul agent defaults to localhost.
        default: localhost
        type: str

   http    Checks can be registered with an HTTP endpoint. This means
           that Consul will check that the http endpoint returns a
           successful HTTP status.
           Requires `interval' to be provided.
           Mutually exclusive with `script', `ttl' and `tcp'.
        default: null
        type: str

   interval  The interval at which the service check will be run. This
             is a number with a `s' or `m' suffix to signify the units
             of seconds or minutes, for example `15s' or `1m'. If no
             suffix is supplied `s' will be used by default, for
             example `10' will be `10s'.
             Required if one of the parameters `script', `http', or
             `tcp' is specified.
        default: null
        type: str

   notes   Notes to attach to check when registering it.
        default: null
        type: str

   port    The port on which the Consul agent is running.
        default: 8500
        type: int

   scheme  The protocol scheme on which the Consul agent is running.
        default: http
        type: str

   script  The script/command that will be run periodically to check
           the health of the service.
           Requires `interval' to be provided.
           Mutually exclusive with `ttl', `tcp' and `http'.
        default: null
        type: str

   service_address  The address to advertise that the service will be
                    listening on. This value will be passed as the
                    `address' parameter to Consul's
                    `/v1/agent/service/register' API method, so refer
                    to the Consul API documentation for further
                    details.
        default: null
        type: str

   service_id  The ID for the service, must be unique per node. If
               `state=absent', defaults to the service name if
               supplied.
        default: null
        type: str

   service_name  Unique name for the service on a node, must be unique
                 per node, required if registering a service. May be
                 omitted if registering a node level check.
        default: null
        type: str

   service_port  The port on which the service is listening. Can
                 optionally be supplied for registration of a service,
                 that is if `service_name' or `service_id' is set.
        default: null
        type: int

   state   Register or deregister the Consul service, defaults to
           present.
        choices: [present, absent]
        default: present
        type: str

   tags    Tags that will be attached to the service registration.
        default: null
        elements: str
        type: list

   tcp     Checks can be registered with a TCP port. This means that
           Consul will check if the connection attempt to that port is
           successful (that is, the port is currently accepting
           connections). The format is `host:port', for example
           `localhost:80'.
           Requires `interval' to be provided.
           Mutually exclusive with `script', `ttl' and `http'.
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

   token   The token key identifying an ACL rule set. May be required
           to register services.
        default: null
        type: str

   ttl     Checks can be registered with a TTL instead of a `script'
           and `interval' this means that the service will check in
           with the agent before the TTL expires. If it does not the
           check will be considered failed. Required if registering a
           check and the script an interval are missing Similar to the
           interval this is a number with a `s' or `m' suffix to
           signify the units of seconds or minutes, for example `15s'
           or `1m'. If no suffix is supplied `s' will be used by
           default, for example `10' will be `10s'.
           Mutually exclusive with `script', `tcp' and `http'.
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
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  python-consul, requests


[1mAUTHOR[0m: Steve Gargan (@sgargan)

[1mEXAMPLES:[0m
- name: Register nginx service with the local Consul agent
  community.general.consul:
    service_name: nginx
    service_port: 80

- name: Register nginx service with curl check
  community.general.consul:
    service_name: nginx
    service_port: 80
    script: curl http://localhost
    interval: 60s

- name: register nginx with a tcp check
  community.general.consul:
    service_name: nginx
    service_port: 80
    interval: 60s
    tcp: localhost:80

- name: Register nginx with an http check
  community.general.consul:
    service_name: nginx
    service_port: 80
    interval: 60s
    http: http://localhost:80/status

- name: Register external service nginx available at 10.1.5.23
  community.general.consul:
    service_name: nginx
    service_port: 80
    service_address: 10.1.5.23

- name: Register nginx with some service tags
  community.general.consul:
    service_name: nginx
    service_port: 80
    tags:
      - prod
      - webservers

- name: Remove nginx service
  community.general.consul:
    service_name: nginx
    state: absent

- name: Register celery worker service
  community.general.consul:
    service_name: celery-worker
    tags:
      - prod
      - worker

- name: Create a node level check to test disk usage
  community.general.consul:
    check_name: Disk usage
    check_id: disk_usage
    script: /opt/disk_usage.py
    interval: 5m

- name: Register an http check against a service that's already registered
  community.general.consul:
    check_name: nginx-check2
    check_id: nginx-check2
    service_id: nginx
    interval: 60s
    http: http://localhost:80/morestatus

