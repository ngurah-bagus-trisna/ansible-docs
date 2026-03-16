> MODULE [1mcommunity.general.redis_data[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/redis_data.py)

  Set key value pairs in Redis database.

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

   existing  Only set key if it already exists.
        default: null
        type: bool

   expiration  Expiration time in milliseconds. Setting this flag will
               always result in a change in the database.
        default: null
        type: int

   keep_ttl  Retain the time to live associated with the key.
        default: null
        type: bool

   [1mkey[0m     Database key.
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

   non_existing  Only set key if it does not already exist.
        default: null
        type: bool

   state   State of the key.
        choices: [present, absent]
        default: present
        type: str

   tls     Specify whether or not to use TLS for the connection.
        default: true
        type: bool

   validate_certs  Specify whether or not to validate TLS
                   certificates.
                   This should only be turned off for personally
                   controlled sites or with `localhost' as target.
        default: true
        type: bool

   value   Value that key should be set to.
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
      * Requires the `redis' Python package on the remote host.
        You can install it with pip (`pip install redis') or
        with a package manager. Information on the library can
        be found at https://github.com/andymccurdy/redis-py.

[1mSEE ALSO:[0m
      * Module community.general.redis_data_incr
      * Module community.general.redis_data_info
      * Module community.general.redis

[1mREQUIREMENTS:[0m  redis, certifi


[1mAUTHOR[0m: Andreas Botzner (@paginabianca)

[1mEXAMPLES:[0m
- name: Set key foo=bar on localhost with no username
  community.general.redis_data:
    login_host: localhost
    login_password: supersecret
    key: foo
    value: bar
    state: present

- name: Set key foo=bar if non existing with expiration of 30s
  community.general.redis_data:
    login_host: localhost
    login_password: supersecret
    key: foo
    value: bar
    non_existing: true
    expiration: 30000
    state: present

- name: Set key foo=bar if existing and keep current TTL
  community.general.redis_data:
    login_host: localhost
    login_password: supersecret
    key: foo
    value: bar
    existing: true
    keep_ttl: true

- name: Set key foo=bar on redishost with custom ca-cert file
  community.general.redis_data:
    login_host: redishost
    login_password: supersecret
    login_user: someuser
    validate_certs: true
    ssl_ca_certs: /path/to/ca/certs
    key: foo
    value: bar

- name: Delete key foo on localhost with no username
  community.general.redis_data:
    login_host: localhost
    login_password: supersecret
    key: foo
    state: absent

[1mRETURN VALUES:[0m

   msg     A short message.
        returned: always
        sample: 'Set key: foo to bar'
        type: str

   old_value  Value of key before setting.
        returned: on_success if `state=present' and key exists in database.
        sample: old_value_of_key
        type: str

   value   Value key was set to.
        returned: on success if `state=present'.
        sample: new_value_of_key
        type: str

