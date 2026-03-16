> MODULE [1mcommunity.general.oneandone_monitoring_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneandone_monitoring_policy.py)

  Create, remove, update monitoring policies (and add/remove ports,
  processes, and servers). This module has a dependency on 1and1 >=
  1.0.

[1mOPTIONS[0m (red indicates it is required):

   add_ports  Ports to add to the monitoring policy.
        default: []
        elements: dict
        type: list

   add_processes  Processes to add to the monitoring policy.
        default: []
        elements: dict
        type: list

   add_servers  Servers to add to the monitoring policy.
        default: []
        elements: str
        type: list

   agent   Set true for using agent.
        default: null
        type: str

   api_url  Custom API URL. Overrides the `ONEANDONE_API_URL'
            environment variable.
        default: null
        type: str

   auth_token  Authenticating API token provided by 1&1.
        default: null
        type: str

   description  Monitoring policy description. maxLength=256.
        default: null
        type: str

   email   User's email. maxLength=128.
        default: null
        type: str

   monitoring_policy  The identifier (id or name) of the monitoring
                      policy used with update state.
        default: null
        type: str

   name    Monitoring policy name used with present state. Used as
           identifier (id or name) when used with absent state.
           maxLength=128.
        default: null
        type: str

   ports   Array of ports that will be monitoring.
        default: []
        elements: dict
        type: list
        suboptions:

           [1malert_if[0m  Case of alert.
          choices: [RESPONDING, NOT_RESPONDING]

           [1memail_notification[0m  Set true for sending e-mail
                               notifications.

           [1mport[0m  Port number. minimum=1, maximum=65535.

           [1mprotocol[0m  Internet protocol.
          choices: [TCP, UDP]

   processes  Array of processes that will be monitoring.
        default: []
        elements: dict
        type: list
        suboptions:

           [1malert_if[0m  Case of alert.
          choices: [RUNNING, NOT_RUNNING]

           [1mprocess[0m  Name of the process. maxLength=50.

   remove_ports  Ports to remove from the monitoring policy.
        default: []
        elements: str
        type: list

   remove_processes  Processes to remove from the monitoring policy.
        default: []
        elements: str
        type: list

   remove_servers  Servers to remove from the monitoring policy.
        default: []
        elements: str
        type: list

   state   Define a monitoring policy's state to create, remove,
           update.
        choices: [present, absent, update]
        default: present
        type: str

   thresholds  Monitoring policy thresholds. Each of the suboptions
               have warning and critical, which both have alert and
               value suboptions. Warning is used to set limits for
               warning alerts, critical is used to set critical
               alerts. alert enables alert, and value is used to
               advise when the value is exceeded.
        default: []
        elements: dict
        type: list
        suboptions:

           [1mcpu[0m  Consumption limits of CPU.

           [1mdisk[0m  Consumption limits of hard disk.

           [1minternal_ping[0m  Response limits of internal ping.

           [1mram[0m  Consumption limits of RAM.

           [1mtransfer[0m  Consumption limits for transfer.

   update_ports  Ports to be updated on the monitoring policy.
        default: []
        elements: dict
        type: list

   update_processes  Processes to be updated on the monitoring policy.
        default: []
        elements: dict
        type: list

   wait    Wait for the instance to be in state 'running' before
           returning.
        default: true
        type: bool

   wait_interval  Defines the number of seconds to wait when using the
                  _wait_for methods.
        default: 5
        type: int

   wait_timeout  How long before wait gives up, in seconds.
        default: 600
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  1and1


[1mAUTHOR[0m: Amel Ajdinovic (@aajdinov), Ethan Devenport (@edevenport)

[1mEXAMPLES:[0m
- name: Create a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    name: ansible monitoring policy
    description: Testing creation of a monitoring policy with ansible
    email: your@emailaddress.com
    agent: true
    thresholds:
      - cpu:
          warning:
            value: 80
            alert: false
          critical:
            value: 92
            alert: false
      - ram:
          warning:
            value: 80
            alert: false
          critical:
            value: 90
            alert: false
      - disk:
          warning:
            value: 80
            alert: false
          critical:
            value: 90
            alert: false
      - internal_ping:
          warning:
            value: 50
            alert: false
          critical:
            value: 100
            alert: false
      - transfer:
          warning:
            value: 1000
            alert: false
          critical:
            value: 2000
            alert: false
    ports:
      - protocol: TCP
        port: 22
        alert_if: RESPONDING
        email_notification: false
    processes:
      - process: test
        alert_if: NOT_RUNNING
        email_notification: false
    wait: true

- name: Destroy a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    state: absent
    name: ansible monitoring policy

- name: Update a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy
    name: ansible monitoring policy updated
    description: Testing creation of a monitoring policy with ansible updated
    email: another@emailaddress.com
    thresholds:
      - cpu:
          warning:
            value: 70
            alert: false
          critical:
            value: 90
            alert: false
      - ram:
          warning:
            value: 70
            alert: false
          critical:
            value: 80
            alert: false
      - disk:
          warning:
            value: 70
            alert: false
          critical:
            value: 80
            alert: false
      - internal_ping:
          warning:
            value: 60
            alert: false
          critical:
            value: 90
            alert: false
      - transfer:
          warning:
            value: 900
            alert: false
          critical:
            value: 1900
            alert: false
    wait: true
    state: update

- name: Add a port to a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    add_ports:
      - protocol: TCP
        port: 33
        alert_if: RESPONDING
        email_notification: false
    wait: true
    state: update

- name: Update existing ports of a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    update_ports:
      - id: existing_port_id
        protocol: TCP
        port: 34
        alert_if: RESPONDING
        email_notification: false
      - id: existing_port_id
        protocol: TCP
        port: 23
        alert_if: RESPONDING
        email_notification: false
    wait: true
    state: update

- name: Remove a port from a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    remove_ports:
      - port_id
    state: update

- name: Add a process to a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    add_processes:
      - process: test_2
        alert_if: NOT_RUNNING
        email_notification: false
    wait: true
    state: update

- name: Update existing processes of a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    update_processes:
      - id: process_id
        process: test_1
        alert_if: NOT_RUNNING
        email_notification: false
      - id: process_id
        process: test_3
        alert_if: NOT_RUNNING
        email_notification: false
    wait: true
    state: update

- name: Remove a process from a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    remove_processes:
      - process_id
    wait: true
    state: update

- name: Add server to a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    add_servers:
      - server id or name
    wait: true
    state: update

- name: Remove server from a monitoring policy
  community.general.oneandone_monitoring_policy:
    auth_token: oneandone_private_api_key
    monitoring_policy: ansible monitoring policy updated
    remove_servers:
      - server01
    wait: true
    state: update

[1mRETURN VALUES:[0m

   monitoring_policy  Information about the monitoring policy that was
                      processed.
        returned: always
        sample: '{"id": "92B74394A397ECC3359825C1656D67A6", "name": "Default Policy"}'
        type: dict

