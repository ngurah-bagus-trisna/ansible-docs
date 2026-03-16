> MODULE [1mcommunity.general.influxdb_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/influxdb_user.py)

  Manage InfluxDB users.

[1mOPTIONS[0m (red indicates it is required):

   admin   Whether the user should be in the admin role or not.
           Since version 2.8, the role will also be updated.
        default: false
        type: bool

   grants  Privileges to grant to this user.
           Takes a list of dicts containing the "database" and
           "privilege" keys.
           If this argument is not provided, the current grants will
           be left alone.
           If an empty list is provided, all grants for the user will
           be removed.
        default: null
        elements: dict
        type: list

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

   retries  Number of retries client will try before aborting.
            `0' indicates try until success.
            Only available when using `python-influxdb' >= 4.1.0.
        default: 3
        type: int

   ssl     Use https instead of http to connect to InfluxDB server.
        default: false
        type: bool

   state   State of the user.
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

   [1muser_name[0m  Name of the user.
        type: str

   user_password  Password to be set for the user.
        default: null
        type: str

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


[1mAUTHOR[0m: Vitaliy Zhhuta (@zhhuta)

[1mEXAMPLES:[0m
- name: Create a user on localhost using default login credentials
  community.general.influxdb_user:
    user_name: john
    user_password: s3cr3t

- name: Create a user on localhost using custom login credentials
  community.general.influxdb_user:
    user_name: john
    user_password: s3cr3t
    login_username: "{{ influxdb_username }}"
    login_password: "{{ influxdb_password }}"

- name: Create an admin user on a remote host using custom login credentials
  community.general.influxdb_user:
    user_name: john
    user_password: s3cr3t
    admin: true
    hostname: "{{ influxdb_hostname }}"
    login_username: "{{ influxdb_username }}"
    login_password: "{{ influxdb_password }}"

- name: Create a user on localhost with privileges
  community.general.influxdb_user:
    user_name: john
    user_password: s3cr3t
    login_username: "{{ influxdb_username }}"
    login_password: "{{ influxdb_password }}"
    grants:
      - database: 'collectd'
        privilege: 'WRITE'
      - database: 'graphite'
        privilege: 'READ'

- name: Destroy a user using custom login credentials
  community.general.influxdb_user:
    user_name: john
    login_username: "{{ influxdb_username }}"
    login_password: "{{ influxdb_password }}"
    state: absent

