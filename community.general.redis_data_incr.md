> MODULE [1mcommunity.general.redis_data_incr[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/redis_data_incr.py)

  Increment integers or float keys in Redis database and get new
  value.
  Default increment for all keys is `1'. For specific increments use
  the `increment_int' and `increment_float' options.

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

   increment_float  Float amount to increment the key by.
                    This only works with keys that contain float
                    values in their string representation.
        default: null
        type: float

   increment_int  Integer amount to increment the key by.
        default: null
        type: int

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
        - For `check_mode' to work, the specified `login_user' needs permission to run the
          `GET' command on the key, otherwise the module will fail.
        - When using `check_mode' the module will try to calculate the value that Redis would
          return. If the key is not present, `0.0' is used as value.
        support: partial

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
      * Module community.general.redis_data
      * Module community.general.redis_data_info
      * Module community.general.redis

[1mREQUIREMENTS:[0m  redis, certifi


[1mAUTHOR[0m: Andreas Botzner (@paginabianca)

[1mEXAMPLES:[0m
- name: Increment integer key foo on localhost with no username and print new value
  community.general.redis_data_incr:
    login_host: localhost
    login_password: supersecret
    key: foo
    increment_int: 1
  register: result
- name: Print new value
  debug:
    var: result.value

- name: Increment float key foo by 20.4
  community.general.redis_data_incr:
    login_host: redishost
    login_user: redisuser
    login_password: somepass
    key: foo
    increment_float: '20.4'

[1mRETURN VALUES:[0m

   msg     A short message.
        returned: always
        sample: 'Incremented key: foo by 20.4 to 65.9'
        type: str

   value   Incremented value of key.
        returned: on success
        sample: '4039.4'
        type: float

