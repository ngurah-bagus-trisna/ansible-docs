> MODULE [1mcommunity.general.vertica_configuration[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vertica_configuration.py)

  Updates Vertica configuration parameters.

[1mOPTIONS[0m (red indicates it is required):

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

   [1mparameter[0m  Name of the parameter to update.
        aliases: [name]
        type: str

   port    Vertica cluster port to connect to.
        default: '5433'
        type: str

   value   Value of the parameter to be set.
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
- name: Updating load_balance_policy
  community.general.vertica_configuration: name=failovertostandbyafter value='8 hours'

