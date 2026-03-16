> MODULE [1mcommunity.general.consul_session[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_session.py)

  Allows the addition, modification and deletion of sessions in a
  Consul cluster. These sessions can then be used in conjunction with
  key value pairs to implement distributed locks. In depth
  documentation for working with sessions can be found at
  http://www.consul.io/docs/internals/sessions.html.

[1mOPTIONS[0m (red indicates it is required):

   behavior  The optional behavior that can be attached to the session
             when it is created. This controls the behavior when a
             session is invalidated.
        choices: [delete, release]
        default: release
        type: str

   ca_path  The CA bundle to use for https connections.
        default: null
        type: str

   checks  Checks that will be used to verify the session health. If
           all the checks fail, the session will be invalidated and
           any locks associated with the session will be release and
           can be acquired once the associated lock delay has expired.
        default: null
        elements: str
        type: list

   datacenter  The name of the datacenter in which the session exists
               or should be created.
        default: null
        type: str

   delay   The optional lock delay that can be attached to the session
           when it is created. Locks for invalidated sessions ar
           blocked from being acquired until this delay has expired.
           Durations are in seconds.
        default: 15
        type: int

   host    Host of the Consul agent.
        default: localhost
        type: str

   id      ID of the session, required when `state' is either `info'
           or `remove'.
        default: null
        type: str

   name    The name that should be associated with the session.
           Required when `state=node' is used.
        default: null
        type: str

   node    The name of the node that with which the session will be
           associated. By default this is the name of the agent.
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

   state   Whether the session should be present, in other words it
           should be created if it does not exist, or absent, removed
           if present. If created, the `id' for the session is
           returned in the output. If `absent', `id' is required to
           remove the session. Info for a single session, all the
           sessions for a node or all available sessions can be
           retrieved by specifying `info', `node' or `list' for the
           `state'; for `node' or `info', the node `name' or session
           `id' is required as parameter.
        choices: [absent, info, list, node, present]
        default: present
        type: str

   token   The token to use for authorization.
        default: null
        type: str

   ttl     Specifies the duration of a session in seconds (between 10
           and 86400).
        default: null
        type: int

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

        [4maction_group:[0m
        description: Use `group/community.general.consul' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.consul
        support: full
        version_added: 8.3.0
        version_added_collection: community.general

[1mAUTHOR[0m: Steve Gargan (@sgargan), Håkon Lerring (@Hakon)

[1mEXAMPLES:[0m
- name: Register basic session with Consul
  community.general.consul_session:
    name: session1

- name: Register a session with an existing check
  community.general.consul_session:
    name: session_with_check
    checks:
      - existing_check_name

- name: Register a session with lock_delay
  community.general.consul_session:
    name: session_with_delay
    delay: 20s

- name: Retrieve info about session by id
  community.general.consul_session:
    id: session_id
    state: info

- name: Retrieve active sessions
  community.general.consul_session:
    state: list

- name: Register session with a ttl
  community.general.consul_session:
    name: session-with-ttl
    ttl: 600 # sec

