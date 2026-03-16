> MODULE [1mcommunity.general.odbc[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/odbc.py)

  Read/Write info using ODBC drivers.

[1mOPTIONS[0m (red indicates it is required):

   commit  Perform a commit after the execution of the SQL query.
           Some databases allow a commit after a select whereas others
           raise an exception.
           Default is `true' to support legacy module behavior.
        default: true
        type: bool

   [1mdsn[0m     The connection string passed into ODBC.
        type: str

   params  Parameters to pass to the SQL query.
        default: null
        elements: str
        type: list

   [1mquery[0m   The SQL query to perform.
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
      * Like the command module, this module always returns
        `changed=true' whether or not the query would change the
        database.
      * To alter this behavior you can use `changed_when': [true
        or false].
      * For details about return values (`description' and
        `row_count') see
        https://github.com/mkleehammer/pyodbc/wiki/Cursor.

[1mREQUIREMENTS:[0m  pyodbc


[1mAUTHOR[0m: John Westcott IV (@john-westcott-iv)

[1mEXAMPLES:[0m
- name: Set some values in the test db
  community.general.odbc:
    dsn: "DRIVER={ODBC Driver 13 for SQL Server};Server=db.ansible.com;Database=my_db;UID=admin;PWD=password;"
    query: "Select * from table_a where column1 = ?"
    params:
      - "value1"
    commit: false
  changed_when: false

[1mRETURN VALUES:[0m

   description  List of dicts about the columns selected from the
                cursors, likely empty for DDL statements. See notes.
        elements: dict
        returned: success
        type: list

   results  List of lists of strings containing selected rows, likely
            empty for DDL statements.
        elements: list
        returned: success
        type: list

   row_count  The number of rows selected or modified according to the
              cursor defaults to `-1'. See notes.
        returned: success
        type: str

