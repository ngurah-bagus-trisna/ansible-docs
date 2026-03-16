> MODULE [1mcommunity.general.influxdb_query[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/influxdb_query.py)

  Query data points from InfluxDB.

[1mOPTIONS[0m (red indicates it is required):

   [1mdatabase_name[0m  Name of the database.
        type: str

   hostname  The hostname or IP address on which InfluxDB server is
             listening.
        default: localhost
        type: str

   password  Password that will be used to authenticate against
             InfluxDB server.
        aliases: [login_password]
        default: root
        type: str

   path    The path on which InfluxDB server is accessible.
           Only available when using python-influxdb >= 5.1.0.
        default: ''
        type: str

   port    The port on which InfluxDB server is listening.
        default: 8086
        type: int

   proxies  HTTP(S) proxy to use for Requests to connect to InfluxDB
            server.
        default: {}
        type: dict

   [1mquery[0m   Query to be executed.
        type: str

   retries  Number of retries client will try before aborting.
            `0' indicates try until success.
            Only available when using `python-influxdb' >= 4.1.0.
        default: 3
        type: int

   ssl     Use https instead of http to connect to InfluxDB server.
        default: false
        type: bool

   timeout  Number of seconds Requests will wait for client to
            establish a connection.
        default: null
        type: int

   udp_port  UDP port to connect to InfluxDB server.
        default: 4444
        type: int

   use_udp  Use UDP to connect to InfluxDB server.
        default: false
        type: bool

   username  Username that will be used to authenticate against
             InfluxDB server.
        aliases: [login_username]
        default: root
        type: str

   validate_certs  If set to `false', the SSL certificates will not be
                   validated.
                   This should only set to `false' used on personally
                   controlled sites using self-signed certificates.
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

[1mREQUIREMENTS:[0m  influxdb >= 0.9


[1mAUTHOR[0m: René Moser (@resmo)

[1mEXAMPLES:[0m
- name: Query connections
  community.general.influxdb_query:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    query: "select mean(value) from connections"
  register: connection

- name: Query connections with tags filters
  community.general.influxdb_query:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    query: "select mean(value) from connections where region='zue01' and host='server01'"
  register: connection

- name: Print results from the query
  ansible.builtin.debug:
    var: connection.query_results

[1mRETURN VALUES:[0m

   query_results  Result from the query.
        returned: success
        sample: [{mean: 1245.5333333333333, time: '1970-01-01T00:00:00Z'}]
        type: list

