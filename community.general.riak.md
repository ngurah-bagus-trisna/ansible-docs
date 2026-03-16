> MODULE [1mcommunity.general.riak[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/riak.py)

  This module can be used to join nodes to a cluster, check the status
  of the cluster.

[1mOPTIONS[0m (red indicates it is required):

   command  The command you would like to perform against the cluster.
        choices: [ping, kv_test, join, plan, commit]
        default: null
        type: str

   config_dir  The path to the riak configuration directory.
        default: /etc/riak
        type: path

   http_conn  The IP address and port that is listening for Riak HTTP
              queries.
        default: 127.0.0.1:8098
        type: str

   target_node  The target node for certain operations (join, ping).
        default: riak@127.0.0.1
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

   wait_for_handoffs  Number of seconds to wait for handoffs to
                      complete.
        default: 0
        type: int

   wait_for_ring  Number of seconds to wait for all nodes to agree on
                  the ring.
        default: 0
        type: int

   wait_for_service  Waits for a riak service to come online before
                     continuing.
        choices: [kv]
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: James Martin (@jsmartin), Drew Kerrigan (@drewkerrigan)

[1mEXAMPLES:[0m
- name: "Join's a Riak node to another node"
  community.general.riak:
    command: join
    target_node: riak@10.1.1.1

- name: Wait for handoffs to finish. Use with async and poll.
  community.general.riak:
    wait_for_handoffs: true

- name: Wait for riak_kv service to startup
  community.general.riak:
    wait_for_service: kv

