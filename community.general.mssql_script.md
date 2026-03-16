> MODULE [1mcommunity.general.mssql_script[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/mssql_script.py)

  Execute SQL scripts on a MSSQL database.

[1mOPTIONS[0m (red indicates it is required):

   [1mlogin_host[0m  Host running the database.
        type: str

   login_password  The password used to authenticate with.
        default: null
        type: str

   login_port  Port of the MSSQL server. Requires `login_host' be
               defined as well.
        default: 1433
        type: int

   login_user  The username used to authenticate with.
        default: null
        type: str

   name    Database to run script against.
        aliases: [db]
        default: ''
        type: str

   output  With `default' each row will be returned as a list of
           values. See `query_results'.
           Output format `dict' will return dictionary with the column
           names as keys. See `query_results_dict'.
           `dict' requires named columns to be returned by each query
           otherwise an error is thrown.
        choices: [dict, default]
        default: default
        type: str

   params  Parameters passed to the script as SQL parameters. (Query
           `'SELECT %(name)s"'' with `example: '{"name": "John
           Doe"}'.)'.
        default: null
        type: dict

   [1mscript[0m  The SQL script to be executed.
           Script can contain multiple SQL statements. Multiple
           Batches can be separated by `GO' command.
           Each batch must return at least one result set.
        type: str

   transaction  If transactional mode is requested, start a
                transaction and commit the change only if the script
                succeed. Otherwise, rollback the transaction.
                If transactional mode is not requested (default),
                automatically commit the change.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - The script will not be executed in check mode.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Requires the pymssql Python package on the remote host.
        For Ubuntu, this is as easy as `pip install pymssql'
        (See ansible.builtin.pip).

[1mREQUIREMENTS:[0m  pymssql


[1mAUTHOR[0m: Kris Budde (@kbudde)

[1mEXAMPLES:[0m
- name: Check DB connection
  community.general.mssql_script:
    login_user: "{{ mssql_login_user }}"
    login_password: "{{ mssql_login_password }}"
    login_host: "{{ mssql_host }}"
    login_port: "{{ mssql_port }}"
    db: master
    script: "SELECT 1"

- name: Query with parameter
  community.general.mssql_script:
    login_user: "{{ mssql_login_user }}"
    login_password: "{{ mssql_login_password }}"
    login_host: "{{ mssql_host }}"
    login_port: "{{ mssql_port }}"
    script: |
      SELECT name, state_desc FROM sys.databases WHERE name = %(dbname)s
    params:
      dbname: msdb
  register: result_params
- assert:
    that:
      - result_params.query_results[0][0][0][0] == 'msdb'
      - result_params.query_results[0][0][0][1] == 'ONLINE'

- name: Query within a transaction
  community.general.mssql_script:
    login_user: "{{ mssql_login_user }}"
    login_password: "{{ mssql_login_password }}"
    login_host: "{{ mssql_host }}"
    login_port: "{{ mssql_port }}"
    script: |
      UPDATE sys.SomeTable SET desc = 'some_table_desc' WHERE name = %(dbname)s
      UPDATE sys.AnotherTable SET desc = 'another_table_desc' WHERE name = %(dbname)s
    transaction: true
    params:
      dbname: msdb

- name: two batches with default output
  community.general.mssql_script:
    login_user: "{{ mssql_login_user }}"
    login_password: "{{ mssql_login_password }}"
    login_host: "{{ mssql_host }}"
    login_port: "{{ mssql_port }}"
    script: |
      SELECT 'Batch 0 - Select 0'
      SELECT 'Batch 0 - Select 1'
      GO
      SELECT 'Batch 1 - Select 0'
  register: result_batches
- assert:
    that:
      - result_batches.query_results | length == 2 # two batch results
      - result_batches.query_results[0] | length == 2 # two selects in first batch
      - result_batches.query_results[0][0] | length == 1 # one row in first select
      - result_batches.query_results[0][0][0] | length == 1 # one column in first row
      - result_batches.query_results[0][0][0][0] == 'Batch 0 - Select 0' # each row contains a list of values.

- name: two batches with dict output
  community.general.mssql_script:
    login_user: "{{ mssql_login_user }}"
    login_password: "{{ mssql_login_password }}"
    login_host: "{{ mssql_host }}"
    login_port: "{{ mssql_port }}"
    output: dict
    script: |
      SELECT 'Batch 0 - Select 0' as b0s0
      SELECT 'Batch 0 - Select 1' as b0s1
      GO
      SELECT 'Batch 1 - Select 0' as b1s0
  register: result_batches_dict
- assert:
    that:
      - result_batches_dict.query_results_dict | length == 2 # two batch results
      - result_batches_dict.query_results_dict[0] | length == 2 # two selects in first batch
      - result_batches_dict.query_results_dict[0][0] | length == 1 # one row in first select
      - result_batches_dict.query_results_dict[0][0][0]['b0s0'] == 'Batch 0 - Select 0' # column 'b0s0' of first row

[1mRETURN VALUES:[0m

   query_results  List of batches (queries separated by `GO' keyword).
        elements: list
        returned: success and `output=default'
        sample: [[[[Batch 0 - Select 0]], [[Batch 0 - Select 1]]], [[[Batch 1 - Select 0]]]]
        type: list
        contains:

           queries  List of result sets of each query.
                    If a query returns no results, the results of this
                    and all the following queries will not be included
                    in the output.
                    Use the `GO' keyword in `script' to separate
                    queries.
          elements: list
          type: list
          contains:

             rows  List of rows returned by query.
            elements: list
            type: list
            contains:

               column_value  List of column values.
                             Any non-standard JSON type is converted
                             to string.
              example: [Batch 0 - Select 0]
              returned: success, if output is default
              type: list

   query_results_dict  List of batches (queries separated by `GO'
                       keyword).
        elements: list
        returned: success and `output=dict'
        sample: [[[[Batch 0 - Select 0]], [[Batch 0 - Select 1]]], [[[Batch 1 - Select 0]]]]
        type: list
        contains:

           queries  List of result sets of each query.
                    If a query returns no results, the results of this
                    and all the following queries will not be included
                    in the output. Use `GO' keyword to separate
                    queries.
          elements: list
          type: list
          contains:

             rows  List of rows returned by query.
            elements: list
            type: list
            contains:

               column_dict  Dictionary of column names and values.
                            Any non-standard JSON type is converted to
                            string.
              example:
                col_name: Batch 0 - Select 0
              returned: success, if output is dict
              type: dict

