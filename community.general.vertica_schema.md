> MODULE [1mcommunity.general.vertica_schema[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vertica_schema.py)

  Adds or removes Vertica database schema and, optionally, roles with
  schema access privileges.
  A schema is not removed until all the objects have been dropped.
  In such a situation, if the module tries to remove the schema it
  fails and only remove roles created for the schema if they have no
  dependencies.

[1mOPTIONS[0m (red indicates it is required):

   cluster  Name of the Vertica cluster.
        default: localhost
        type: str

   create_roles  Comma separated list of roles to create and grant
                 usage and create access to the schema.
        aliases: [create_role]
        default: null
        type: str

   db      Name of the Vertica database.
        default: null
        type: str

   login_password  The password used to authenticate with.
        default: null
        type: str

   login_user  The username used to authenticate with.
        default: dbadmin
        type: str

   owner   Name of the user to set as owner of the schema.
        default: null
        type: str

   port    Vertica cluster port to connect to.
        default: '5433'
        type: str

   [1mschema[0m  Name of the schema to add or remove.
        aliases: [name]
        type: str

   state   Whether to create `present', or drop `absent' a schema.
        choices: [present, absent]
        default: present
        type: str

   usage_roles  Comma separated list of roles to create and grant
                usage access to the schema.
        aliases: [usage_role]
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
- name: Creating a new vertica schema
  community.general.vertica_schema: name=schema_name db=db_name state=present

- name: Creating a new schema with specific schema owner
  community.general.vertica_schema: name=schema_name owner=dbowner db=db_name state=present

- name: Creating a new schema with roles
  community.general.vertica_schema: name=schema_name create_roles=schema_name_all usage_roles=schema_name_ro,schema_name_rw
    db=db_name state=present

