> MODULE [1mcommunity.general.consul_kv[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/consul_kv.py)

  Allows the retrieval, addition, modification and deletion of
  key/value entries in a Consul cluster using the agent. The entire
  contents of the record, including the indices, flags and session are
  returned as `value'.
  If the `key' represents a prefix then note that when a value is
  removed, the existing value if any is returned as part of the
  results.
  See http://www.consul.io/docs/agent/http.html#kv for more details.

[1mOPTIONS[0m (red indicates it is required):

   cas     Used when acquiring a lock with a session. If the `cas' is
           `0', then Consul will only put the key if it does not
           already exist. If the `cas' value is non-zero, then the key
           is only set if the index matches the ModifyIndex of that
           key.
        default: null
        type: str

   datacenter  The name of the datacenter to query. If unspecified,
               the query will default to the datacenter of the Consul
               agent on `host'.
        default: null
        type: str

   flags   Opaque positive integer value that can be passed when
           setting a value.
        default: null
        type: str

   host    Host of the Consul agent.
        default: localhost
        type: str

   [1mkey[0m     The key at which the value should be stored.
        type: str

   port    The port on which the Consul agent is running.
        default: 8500
        type: int

   recurse  If the key represents a prefix, each entry with the prefix
            can be retrieved by setting this to `true'.
        default: null
        type: bool

   retrieve  If the `state' is `present' and `value' is set, perform a
             read after setting the value and return this value.
        default: true
        type: bool

   scheme  The protocol scheme on which the Consul agent is running.
        default: http
        type: str

   session  The session that should be used to acquire or release a
            lock associated with a key/value pair.
        default: null
        type: str

   state   The action to take with the supplied key and value. If the
           state is `present' and `value' is set, the key contents
           will be set to the value supplied and `changed' will be set
           to `true' only if the value was different to the current
           contents. If the state is `present' and `value' is not set,
           the existing value associated to the key will be returned.
           The state `absent' will remove the key/value pair, again
           `changed' will be set to `true' only if the key actually
           existed prior to the removal. An attempt can be made to
           obtain or free the lock associated with a key/value pair
           with the states `acquire' or `release' respectively. A
           valid session must be supplied to make the attempt
           `changed' will be `true' if the attempt is successful,
           `false' otherwise.
        choices: [absent, acquire, present, release]
        default: present
        type: str

   token   The token key identifying an ACL rule set that controls
           access to the key value pair.
        default: null
        type: str

   validate_certs  Whether to verify the tls certificate of the Consul
                   agent.
        default: true
        type: bool

   value   The value should be associated with the given key, required
           if `state' is `present'.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  python-consul, requests


[1mAUTHOR[0m: Steve Gargan (@sgargan), Colin Nolan (@colin-nolan)

[1mEXAMPLES:[0m
# If the key does not exist, the value associated to the "data" property in `retrieved_key` will be `None`
# If the key value is empty string, `retrieved_key["data"]["Value"]` will be `None`
- name: Retrieve a value from the key/value store
  community.general.consul_kv:
    key: somekey
  register: retrieved_key

- name: Add or update the value associated with a key in the key/value store
  community.general.consul_kv:
    key: somekey
    value: somevalue

- name: Remove a key from the store
  community.general.consul_kv:
    key: somekey
    state: absent

- name: Add a node to an arbitrary group using Consul inventory (see consul.ini)
  community.general.consul_kv:
    key: ansible/groups/dc1/somenode
    value: top_secret

- name: Register a key/value pair with an associated session
  community.general.consul_kv:
    key: stg/node/server_birthday
    value: 20160509
    session: "{{ sessionid }}"
    state: acquire

