> MODULE [1mcommunity.general.vertica_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vertica_user.py)

  Adds or removes Vertica database user and, optionally, assigns
  roles.
  A user is not removed until all the dependencies have been dropped.
  In such a situation, if the module tries to remove the user it fails
  and only remove roles granted to the user.

[1mOPTIONS[0m (red indicates it is required):

   cluster  Name of the Vertica cluster.
        default: localhost
        type: str

   db      Name of the Vertica database.
        default: null
        type: str

   expired  Sets the user's password expiration.
        default: null
        type: bool

   ldap    Set to `true' if users are authenticated using LDAP.
           The user is created with password expired and set to
           `$ldap$'.
        default: null
        type: bool

   login_password  The password used to authenticate with.
        default: null
        type: str

   login_user  The username used to authenticate with.
        default: dbadmin
        type: str

   password  The user's password encrypted by the MD5 algorithm.
             The password must be generated with the format `"md5" +
             md5[password + username]', resulting in a total of 35
             characters. An easy way to do this is by querying the
             Vertica database with select `'md5'||
             md5('<user_password><user_name>')'.
        default: null
        type: str

   port    Vertica cluster port to connect to.
        default: '5433'
        type: str

   profile  Sets the user's profile.
        default: null
        type: str

   resource_pool  Sets the user's resource pool.
        default: null
        type: str

   roles   Comma separated list of roles to assign to the user.
        aliases: [role]
        default: null
        type: str

   state   Whether to create (`present'), drop (`absent'), or lock
           (`locked') a user.
        choices: [present, absent, locked]
        default: present
        type: str

   [1muser[0m    Name of the user to add or remove.
        aliases: [name]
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
      * The default authentication assumes that you are either
        logging in as or sudo'ing to the `dbadmin' account on
        the host.
      * This module uses `pyodbc', a Python ODBC database
        adapter. You must ensure that `unixODBC' and `pyodbc' is
        installed on the host and properly configured.
      * Configuring `unixODBC' for Vertica requires `Driver =
        /opt/vertica/lib64/libverticaodbc.so' to be added to the
        `Vertica' section of either `/etc/odbcinst.ini' or
        `$HOME/.odbcinst.ini' and both `ErrorMessagesPath =
        /opt/vertica/lib64' and `DriverManagerEncoding = UTF-16'
        to be added to the `Driver' section of either
        `/etc/vertica.ini' or `$HOME/.vertica.ini'.

[1mREQUIREMENTS:[0m  unixODBC, pyodbc


[1mAUTHOR[0m: Dariusz Owczarek (@dareko)

[1mEXAMPLES:[0m
- name: Creating a new vertica user with password
  community.general.vertica_user: name=user_name password=md5<encrypted_password> db=db_name state=present

- name: Creating a new vertica user authenticated via ldap with roles assigned
  community.general.vertica_user: name=user_name ldap=true db=db_name roles=schema_name_ro state=present

