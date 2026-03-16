> MODULE [1mcommunity.general.redis[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/redis.py)

  Unified utility to interact with redis instances.

[1mOPTIONS[0m (red indicates it is required):

   ca_certs  Path to root certificates file. If not set and `tls' is
             set to `true', certifi ca-certificates will be used.
        default: null
        type: str

   client_cert_file  Path to the client certificate file.
        default: null
        type: str

   client_key_file  Path to the client private key file.
        default: null
        type: str

   command  The selected redis command.
            `config' ensures a configuration setting on an instance.
            `flush' flushes all the instance or a specified db.
            `replica' sets a redis instance in replica or master mode.
            (`slave' is an alias for `replica').
        choices: [config, flush, replica, slave]
        default: null
        type: str

   db      The database to flush (used in DB mode) [flush command].
        default: null
        type: int

   flush_mode  Type of flush (all the DBs in a redis instance or a
               specific one) [flush command].
        choices: [all, db]
        default: all
        type: str

   login_host  Specify the target host running the database.
        default: localhost
        type: str

   login_password  Specify the password to authenticate with.
                   Usually not used when target is localhost.
        default: null
        type: str

   login_port  Specify the port to connect to.
        default: 6379
        type: int

   login_user  Specify the user to authenticate with.
               Requires redis <https://pypi.org/project/redis> >=
               3.4.0.
        default: null
        type: str

   master_host  The host of the master instance [replica command].
        default: null
        type: str

   master_port  The port of the master instance [replica command].
        default: null
        type: int

   name    A redis config key.
        default: null
        type: str

   replica_mode  The mode of the redis instance [replica command].
                 `slave' is an alias for `replica'.
        aliases: [slave_mode]
        choices: [master, replica, slave]
        default: replica
        type: str

   tls     Specify whether or not to use TLS for the connection.
        default: false
        type: bool

   validate_certs  Specify whether or not to validate TLS
                   certificates.
                   This should only be turned off for personally
                   controlled sites or with `localhost' as target.
        default: true
        type: bool

   value   A redis config value. When memory size is needed, it is
           possible to specify it in the usual form of 1KB, 2M, 400MB
           where the base is 1024. Units are case insensitive, in
           other words 1m = 1mb = 1M = 1MB.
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

[1mNOTES:[0m
      * Requires the `redis-py' Python package on the remote
        host. You can install it with pip (`pip install redis')
        or with a package manager.
        https://github.com/andymccurdy/redis-py.
      * If the redis master instance you are making replica of
        is password protected this needs to be in the
        `redis.conf' in the `masterauth' variable.
      * Requires the `redis' Python package on the remote host.
        You can install it with pip (`pip install redis') or
        with a package manager. Information on the library can
        be found at https://github.com/andymccurdy/redis-py.

[1mSEE ALSO:[0m
      * Module community.general.redis_info

[1mREQUIREMENTS:[0m  certifi, redis


[1mAUTHOR[0m: Xabier Larrakoetxea (@slok)

[1mEXAMPLES:[0m
- name: Set local redis instance to be a replica of melee.island on port 6377
  community.general.redis:
    command: replica
    master_host: melee.island
    master_port: 6377

- name: Deactivate replica mode
  community.general.redis:
    command: replica
    replica_mode: master

- name: Flush all the redis db
  community.general.redis:
    command: flush
    flush_mode: all

- name: Flush only one db in a redis instance
  community.general.redis:
    command: flush
    db: 1
    flush_mode: db

- name: Configure local redis to have 10000 max clients
  community.general.redis:
    command: config
    name: maxclients
    value: 10000

- name: Configure local redis maxmemory to 4GB
  community.general.redis:
    command: config
    name: maxmemory
    value: 4GB

- name: Configure local redis to have lua time limit of 100 ms
  community.general.redis:
    command: config
    name: lua-time-limit
    value: 100

- name: Connect using TLS and certificate authentication
  community.general.redis:
    command: config
    name: lua-time-limit
    value: 100
    tls: true
    ca_certs: /etc/redis/certs/ca.crt
    client_cert_file: /etc/redis/certs/redis.crt
    client_key_file: /etc/redis/certs/redis.key

