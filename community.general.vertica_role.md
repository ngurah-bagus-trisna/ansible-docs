> MODULE [1mcommunity.general.vertica_role[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vertica_role.py)

  Adds or removes Vertica database role and, optionally, assign other
  roles.

[1mOPTIONS[0m (red indicates it is required):

   assigned_roles  Comma separated list of roles to assign to the
                   role.
        aliases: [assigned_role]
        default: null
        type: str

   cluster  Name of the Vertica cluster.
        default: localhost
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

   port    Vertica cluster port to connect to.
        default: '5433'
        type: str

   [1mrole[0m    Name of the role to add or remove.
        aliases: [name]
        type: str

   state   Whether to create `present', drop `absent' or lock `locked'
           a role.
        choices: [present, absent]
        default: present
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
- name: Creating a new vertica role
  community.general.vertica_role: name=role_name db=db_name state=present

- name: Creating a new vertica role with other role assigned
  community.general.vertica_role: name=role_name assigned_role=other_role_name state=present

