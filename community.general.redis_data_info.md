> MODULE [1mcommunity.general.redis_data_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/redis_data_info.py)

  Get value of keys in Redis database.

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

   tls     Specify whether or not to use TLS for the connection.
        default: true
        type: bool

   validate_certs  Specify whether or not to validate TLS
                   certificates.
                   This should only be turned off for personally
                   controlled sites or with `localhost' as target.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * Requires the `redis' Python package on the remote host.
        You can install it with pip (`pip install redis') or
        with a package manager. Information on the library can
        be found at https://github.com/andymccurdy/redis-py.

[1mSEE ALSO:[0m
      * Module community.general.redis_data
      * Module community.general.redis_data_incr
      * Module community.general.redis_info
      * Module community.general.redis

[1mREQUIREMENTS:[0m  redis, certifi


[1mAUTHOR[0m: Andreas Botzner (@paginabianca)

[1mEXAMPLES:[0m
- name: Get key foo=bar from loalhost with no username
  community.general.redis_data_info:
    login_host: localhost
    login_password: supersecret
    key: foo

- name: Get key foo=bar on redishost with custom ca-cert file
  community.general.redis_data_info:
    login_host: redishost
    login_password: supersecret
    login_user: somuser
    validate_certs: true
    ssl_ca_certs: /path/to/ca/certs
    key: foo

[1mRETURN VALUES:[0m

   exists  If they key exists in the database.
        returned: on success
        type: bool

   msg     A short message.
        returned: always
        sample: 'Got key: foo with value: bar'
        type: str

   value   Value key was set to.
        returned: if existing
        sample: value_of_some_key
        type: str

