> MODULE [1mcommunity.general.etcd3[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/etcd3.py)

  Sets or deletes values in etcd3 cluster using its v3 API.
  Needs python etcd3 lib to work.

[1mOPTIONS[0m (red indicates it is required):

   ca_cert  The Certificate Authority to use to verify the etcd host.
            Required if `client_cert' and `client_key' are defined.
        default: null
        type: path

   client_cert  PEM formatted certificate chain file to be used for
                SSL client authentication.
                Required if `client_key' is defined.
        default: null
        type: path

   client_key  PEM formatted file that contains your private key to be
               used for SSL client authentication.
               Required if `client_cert' is defined.
        default: null
        type: path

   host    The IP address of the cluster.
        default: localhost
        type: str

   [1mkey[0m     The key where the information is stored in the cluster.
        type: str

   password  The password to use for authentication.
             Required if `user' is defined.
        default: null
        type: str

   port    The port number used to connect to the cluster.
        default: 2379
        type: int

   [1mstate[0m   The state of the value for the key.
           Can be present or absent.
        choices: [present, absent]
        type: str

   timeout  The socket level timeout in seconds.
        default: null
        type: int

   user    The etcd user to authenticate with.
        default: null
        type: str

   [1mvalue[0m   The information stored.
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

[1mREQUIREMENTS:[0m  etcd3


[1mAUTHOR[0m: Jean-Philippe Evrard (@evrardjp), Victor Fauth (@vfauth)

[1mEXAMPLES:[0m
- name: Store a value "bar" under the key "foo" for a cluster located "http://localhost:2379"
  community.general.etcd3:
    key: "foo"
    value: "baz3"
    host: "localhost"
    port: 2379
    state: "present"

- name: Authenticate using user/password combination with a timeout of 10 seconds
  community.general.etcd3:
    key: "foo"
    value: "baz3"
    state: "present"
    user: "someone"
    password: "password123"
    timeout: 10

- name: Authenticate using TLS certificates
  community.general.etcd3:
    key: "foo"
    value: "baz3"
    state: "present"
    ca_cert: "/etc/ssl/certs/CA_CERT.pem"
    client_cert: "/etc/ssl/certs/cert.crt"
    client_key: "/etc/ssl/private/key.pem"

[1mRETURN VALUES:[0m

   key     The key that was queried.
        returned: always
        type: str

   old_value  The previous value in the cluster.
        returned: always
        type: str

