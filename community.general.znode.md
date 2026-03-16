> MODULE [1mcommunity.general.znode[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/znode.py)

  Create, delete, retrieve, and update znodes using ZooKeeper.

[1mOPTIONS[0m (red indicates it is required):

   auth_credential  The authentication credential value. Depends on
                    `auth_scheme'.
                    The format for `auth_scheme=digest' is
                    `user:password', and the format for
                    `auth_scheme=sasl' is `user:password'.
        default: null
        type: str

   auth_scheme  Authentication scheme.
        choices: [digest, sasl]
        default: digest
        type: str

   [1mhosts[0m   A list of ZooKeeper servers (format `[server]:[port]').
        type: str

   [1mname[0m    The path of the znode.
        type: str

   op      An operation to perform. Mutually exclusive with state.
        choices: [get, wait, list]
        default: null
        type: str

   recursive  Recursively delete node and all its children.
        default: false
        type: bool

   state   The state to enforce. Mutually exclusive with op.
        choices: [present, absent]
        default: null
        type: str

   timeout  The amount of time to wait for a node to appear.
        default: 300
        type: int

   use_tls  Using TLS/SSL or not.
        default: false
        type: bool

   value   The value assigned to the znode.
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

[1mREQUIREMENTS:[0m  kazoo >= 2.1


[1mAUTHOR[0m: Trey Perry (@treyperry)

[1mEXAMPLES:[0m
- name: Creating or updating a znode with a given value
  community.general.znode:
    hosts: 'localhost:2181'
    name: /mypath
    value: myvalue
    state: present

- name: Getting the value and stat structure for a znode
  community.general.znode:
    hosts: 'localhost:2181'
    name: /mypath
    op: get

- name: Getting the value and stat structure for a znode using digest authentication
  community.general.znode:
    hosts: 'localhost:2181'
    auth_credential: 'user1:s3cr3t'
    name: /secretmypath
    op: get

- name: Listing a particular znode's children
  community.general.znode:
    hosts: 'localhost:2181'
    name: /zookeeper
    op: list

- name: Waiting 20 seconds for a znode to appear at path /mypath
  community.general.znode:
    hosts: 'localhost:2181'
    name: /mypath
    op: wait
    timeout: 20

- name: Deleting a znode at path /mypath
  community.general.znode:
    hosts: 'localhost:2181'
    name: /mypath
    state: absent

- name: Creating or updating a znode with a given value on a remote Zookeeper
  community.general.znode:
    hosts: 'my-zookeeper-node:2181'
    name: /mypath
    value: myvalue
    state: present
  delegate_to: 127.0.0.1

