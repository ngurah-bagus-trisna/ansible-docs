> MODULE [1mcommunity.general.read_csv[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/read_csv.py)

  Read a CSV file and return a list or a dictionary, containing one
  dictionary per row.

[1mOPTIONS[0m (red indicates it is required):

   delimiter  A one-character string used to separate fields.
              When using this parameter, you change the default value
              used by `dialect'.
              The default value depends on the dialect used.
        default: null
        type: str

   dialect  The CSV dialect to use when parsing the CSV file.
            Possible values include `excel', `excel-tab' or `unix'.
        default: excel
        type: str

   fieldnames  A list of field names for every column.
               This is needed if the CSV does not have a header.
        default: null
        elements: str
        type: list

   key     The column name used as a key for the resulting dictionary.
           If `key' is unset, the module returns a list of
           dictionaries, where each dictionary is a row in the CSV
           file.
        default: null
        type: str

   [1mpath[0m    The CSV filename to read data from.
        aliases: [filename]
        type: path

   skipinitialspace  Whether to ignore any whitespaces immediately
                     following the delimiter.
                     When using this parameter, you change the default
                     value used by `dialect'.
                     The default value depends on the dialect used.
        default: null
        type: bool

   strict  Whether to raise an exception on bad CSV input.
           When using this parameter, you change the default value
           used by `dialect'.
           The default value depends on the dialect used.
        default: null
        type: bool

   unique  Whether the `key' used is expected to be unique.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mSEE ALSO:[0m
      * Lookup plugin ansible.builtin.csvfile
           Can be used to do selective lookups in CSV files from
           Jinja.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/csvfile_lookup.html

[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
# Example CSV file with header
#
#   name,uid,gid
#   dag,500,500
#   jeroen,501,500

# Read a CSV file and access user 'dag'
- name: Read users from CSV file and return a dictionary
  community.general.read_csv:
    path: users.csv
    key: name
  register: users
  delegate_to: localhost

- ansible.builtin.debug:
    msg: 'User {{ users.dict.dag.name }} has UID {{ users.dict.dag.uid }} and GID {{ users.dict.dag.gid }}'

# Read a CSV file and access the first item
- name: Read users from CSV file and return a list
  community.general.read_csv:
    path: users.csv
  register: users
  delegate_to: localhost

- ansible.builtin.debug:
    msg: 'User {{ users.list.1.name }} has UID {{ users.list.1.uid }} and GID {{ users.list.1.gid }}'

# Example CSV file without header and semi-colon delimiter
#
#   dag;500;500
#   jeroen;501;500

# Read a CSV file without headers
- name: Read users from CSV file and return a list
  community.general.read_csv:
    path: users.csv
    fieldnames: name,uid,gid
    delimiter: ';'
  register: users
  delegate_to: localhost

[1mRETURN VALUES:[0m

   dict    The CSV content as a dictionary.
        returned: success
        sample:
          dag:
            gid: 500
            name: dag
            uid: 500
          jeroen:
            gid: 500
            name: jeroen
            uid: 501
        type: dict

   list    The CSV content as a list.
        returned: success
        sample: [{gid: 500, name: dag, uid: 500}, {gid: 500, name: jeroen, uid: 501}]
        type: list

