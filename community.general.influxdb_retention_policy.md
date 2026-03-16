> MODULE [1mcommunity.general.influxdb_retention_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/influxdb_retention_policy.py)

  Manage InfluxDB retention policies.

[1mOPTIONS[0m (red indicates it is required):

   [1mdatabase_name[0m  Name of the database.
        type: str

   default  Sets the retention policy as default retention policy.
        default: false
        type: bool

   duration  Determines how long InfluxDB should keep the data. If
             specified, it should be `INF' or at least one hour. If
             not specified, `INF' is assumed. Supports complex
             duration expressions with multiple units.
             Required only if `state' is set to `present'.
        default: null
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

   [1mpolicy_name[0m  Name of the retention policy.
        type: str

   port    The port on which InfluxDB server is listening.
        default: 8086
        type: int

   proxies  HTTP(S) proxy to use for Requests to connect to InfluxDB
            server.
        default: {}
        type: dict

   replication  Determines how many independent copies of each point
                are stored in the cluster.
                Required only if `state' is set to `present'.
        default: null
        type: int

   retries  Number of retries client will try before aborting.
            `0' indicates try until success.
            Only available when using `python-influxdb' >= 4.1.0.
        default: 3
        type: int

   shard_group_duration  Determines the time range covered by a shard
                         group. If specified it must be at least one
                         hour. If not provided, it is determined by
                         InfluxDB by the rentention policy's duration.
                         Supports complex duration expressions with
                         multiple units.
        default: null
        type: str

   ssl     Use https instead of http to connect to InfluxDB server.
        default: false
        type: bool

   state   State of the retention policy.
        choices: [absent, present]
        default: present
        type: str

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

[1mREQUIREMENTS:[0m  influxdb >= 0.9, requests


[1mAUTHOR[0m: Kamil Szczygiel (@kamsz)

[1mEXAMPLES:[0m
# Example influxdb_retention_policy command from Ansible Playbooks
- name: Create 1 hour retention policy
  community.general.influxdb_retention_policy:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    policy_name: test
    duration: 1h
    replication: 1
    ssl: true
    validate_certs: true
    state: present

- name: Create 1 day retention policy with 1 hour shard group duration
  community.general.influxdb_retention_policy:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    policy_name: test
    duration: 1d
    replication: 1
    shard_group_duration: 1h
    state: present

- name: Create 1 week retention policy with 1 day shard group duration
  community.general.influxdb_retention_policy:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    policy_name: test
    duration: 1w
    replication: 1
    shard_group_duration: 1d
    state: present

- name: Create infinite retention policy with 1 week of shard group duration
  community.general.influxdb_retention_policy:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    policy_name: test
    duration: INF
    replication: 1
    ssl: false
    shard_group_duration: 1w
    state: present

- name: Create retention policy with complex durations
  community.general.influxdb_retention_policy:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    policy_name: test
    duration: 5d1h30m
    replication: 1
    ssl: false
    shard_group_duration: 1d10h30m
    state: present

- name: Drop retention policy
  community.general.influxdb_retention_policy:
    hostname: "{{ influxdb_ip_address }}"
    database_name: "{{ influxdb_database_name }}"
    policy_name: test
    state: absent

