> MODULE [1mcommunity.general.mssql_db[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/mssql_db.py)

  Add or remove MSSQL databases from a remote host.

[1mOPTIONS[0m (red indicates it is required):

   autocommit  Automatically commit the change only if the import
               succeed. Sometimes it is necessary to use
               autocommit=true, since some content can not be changed
               within a transaction.
        default: false
        type: bool

   [1mlogin_host[0m  Host running the database.
        type: str

   login_password  The password used to authenticate with.
        default: ''
        type: str

   login_port  Port of the MSSQL server. Requires login_host be
               defined as other than localhost if login_port is used.
        default: '1433'
        type: str

   login_user  The username used to authenticate with.
        default: ''
        type: str

   [1mname[0m    Name of the database to add or remove.
        aliases: [db]
        type: str

   state   The database state.
        choices: [present, absent, import]
        default: present
        type: str

   target  Location, on the remote host, of the dump file to read from
           or write to. Uncompressed SQL files (`.sql') files are
           supported.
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

[1mNOTES:[0m
      * Requires the pymssql Python package on the remote host.
        For Ubuntu, this is as easy as pip install pymssql (See
        ansible.builtin.pip).

[1mREQUIREMENTS:[0m  pymssql


[1mAUTHOR[0m: Vedit Firat Arig (@vedit)

[1mEXAMPLES:[0m
- name: Create a new database with name 'jackdata'
  community.general.mssql_db:
    name: jackdata
    state: present

# Copy database dump file to remote host and restore it to database 'my_db'
- name: Copy database dump file to remote host
  ansible.builtin.copy:
    src: dump.sql
    dest: /tmp

- name: Restore the dump file to database 'my_db'
  community.general.mssql_db:
    name: my_db
    state: import
    target: /tmp/dump.sql

