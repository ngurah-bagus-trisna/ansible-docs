> MODULE [1mcommunity.general.vertica_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vertica_info.py)

  Gathers Vertica database information.

[1mOPTIONS[0m (red indicates it is required):

   cluster  Name of the cluster running the schema.
        default: localhost
        type: str

   db      Name of the database running the schema.
        default: null
        type: str

   login_password  The password used to authenticate with.
        default: null
        type: str

   login_user  The username used to authenticate with.
        default: dbadmin
        type: str

   port    Database port to connect to.
        default: '5433'
        type: str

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
      * The default authentication assumes that you are either
        logging in as or sudo'ing to the `dbadmin' account on
        the host.
      * This module uses `pyodbc', a Python ODBC database
        adapter. You must ensure that `unixODBC' and `pyodbc'
        are installed on the host and properly configured.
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
- name: Gathering vertica facts
  community.general.vertica_info: db=db_name
  register: result

- name: Print schemas
  ansible.builtin.debug:
    msg: "{{ result.vertica_schemas }}"

