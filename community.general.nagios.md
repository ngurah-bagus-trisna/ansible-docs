> MODULE [1mcommunity.general.nagios[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nagios.py)

  The `nagios' module has two basic functions: scheduling downtime and
  toggling alerts for services or hosts.
  The `nagios' module is not idempotent.
  All actions require the `host' parameter to be given explicitly. In
  playbooks you can use the `{{inventory_hostname}}' variable to refer
  to the host the playbook is currently running on.
  You can specify multiple services at once by separating them with
  commas, for example `services=httpd,nfs,puppet'.
  When specifying what service to handle there is a special service
  value, `host', which will handle alerts/downtime/acknowledge for the
  [4mhost itself[0m, for example `services=host'. This keyword may
  not be given with other services at the same time. [1mSetting
  alerts/downtime/acknowledge for a host does not affect
  alerts/downtime/acknowledge for any of the services running on
  it.[0m To schedule downtime for all services on particular host use
  keyword "all", for example `services=all'.

[1mOPTIONS[0m (red indicates it is required):

   [1maction[0m  Action to take.
           The `acknowledge' and `forced_check' actions were added in
           community.general 1.2.0.
        choices: [downtime, delete_downtime, enable_alerts, disable_alerts, silence, unsilence, silence_nagios,
          unsilence_nagios, command, servicegroup_service_downtime, servicegroup_host_downtime,
          acknowledge, forced_check]
        type: str

   author  Author to leave downtime comments as. Only used when
           `action' is `downtime' or `acknowledge'.
        default: Ansible
        type: str

   cmdfile  Path to the nagios [4mcommand file[0m (FIFO pipe). Only
            required if auto-detection fails.
        default: null
        type: str

   command  The raw command to send to nagios, which should not
            include the submitted time header or the line-feed.
            [1mRequired[0m option when using the `command' `action'.
        default: null
        type: str

   comment  Comment when `action' is `downtime' or `acknowledge'.
        default: Scheduling downtime
        type: str

   host    Host to operate on in Nagios.
        default: null
        type: str

   minutes  Minutes to schedule downtime for.
            Only usable with `action=downtime'.
        default: 30
        type: int

   servicegroup  The Servicegroup we want to set downtimes/alerts for.
                 [1mRequired[0m option when using the
                 `servicegroup_service_downtime' and
                 `servicegroup_host_downtime' `action'.
        default: null
        type: str

   services  What to manage downtime/alerts for. Separate multiple
             services with commas.
             [1mRequired[0m option when `action' is one of:
             `downtime', `acknowledge', `forced_check',
             `enable_alerts', `disable_alerts'.
        aliases: [service]
        default: null
        type: str

   start   When downtime should start, in `time_t' format (epoch
           seconds).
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

[1mAUTHOR[0m: Tim Bielawa (@tbielawa)

[1mEXAMPLES:[0m
- name: Set 30 minutes of apache downtime
  community.general.nagios:
    action: downtime
    minutes: 30
    service: httpd
    host: '{{ inventory_hostname }}'

- name: Schedule an hour of HOST downtime
  community.general.nagios:
    action: downtime
    minutes: 60
    service: host
    host: '{{ inventory_hostname }}'

- name: Schedule an hour of HOST downtime starting at 2019-04-23T02:00:00+00:00
  community.general.nagios:
    action: downtime
    start: 1555984800
    minutes: 60
    service: host
    host: '{{ inventory_hostname }}'

- name: Schedule an hour of HOST downtime, with a comment describing the reason
  community.general.nagios:
    action: downtime
    minutes: 60
    service: host
    host: '{{ inventory_hostname }}'
    comment: Rebuilding machine

- name: Schedule downtime for ALL services on HOST
  community.general.nagios:
    action: downtime
    minutes: 45
    service: all
    host: '{{ inventory_hostname }}'

- name: Schedule downtime for a few services
  community.general.nagios:
    action: downtime
    services: frob,foobar,qeuz
    host: '{{ inventory_hostname }}'

- name: Set 30 minutes downtime for all services in servicegroup foo
  community.general.nagios:
    action: servicegroup_service_downtime
    minutes: 30
    servicegroup: foo
    host: '{{ inventory_hostname }}'

- name: Set 30 minutes downtime for all host in servicegroup foo
  community.general.nagios:
    action: servicegroup_host_downtime
    minutes: 30
    servicegroup: foo
    host: '{{ inventory_hostname }}'

- name: Delete all downtime for a given host
  community.general.nagios:
    action: delete_downtime
    host: '{{ inventory_hostname }}'
    service: all

- name: Delete all downtime for HOST with a particular comment
  community.general.nagios:
    action: delete_downtime
    host: '{{ inventory_hostname }}'
    service: host
    comment: Planned maintenance

- name: Acknowledge an HOST with a particular comment
  community.general.nagios:
    action: acknowledge
    service: host
    host: '{{ inventory_hostname }}'
    comment: 'power outage - see casenr 12345'

- name: Acknowledge an active service problem for the httpd service with a particular comment
  community.general.nagios:
    action: acknowledge
    service: httpd
    host: '{{ inventory_hostname }}'
    comment: 'service crashed - see casenr 12345'

- name: Reset a passive service check for snmp trap
  community.general.nagios:
    action: forced_check
    service: snmp
    host: '{{ inventory_hostname }}'

- name: Force an active service check for the httpd service
  community.general.nagios:
    action: forced_check
    service: httpd
    host: '{{ inventory_hostname }}'

- name: Force an active service check for all services of a particular host
  community.general.nagios:
    action: forced_check
    service: all
    host: '{{ inventory_hostname }}'

- name: Force an active service check for a particular host
  community.general.nagios:
    action: forced_check
    service: host
    host: '{{ inventory_hostname }}'

- name: Enable SMART disk alerts
  community.general.nagios:
    action: enable_alerts
    service: smart
    host: '{{ inventory_hostname }}'

- name: Disable httpd and nfs alerts
  community.general.nagios:
    action: disable_alerts
    service: httpd,nfs
    host: '{{ inventory_hostname }}'

- name: Disable HOST alerts
  community.general.nagios:
    action: disable_alerts
    service: host
    host: '{{ inventory_hostname }}'

- name: Silence ALL alerts
  community.general.nagios:
    action: silence
    host: '{{ inventory_hostname }}'

- name: Unsilence all alerts
  community.general.nagios:
    action: unsilence
    host: '{{ inventory_hostname }}'

- name: Shut up nagios
  community.general.nagios:
    action: silence_nagios

- name: Annoy me negios
  community.general.nagios:
    action: unsilence_nagios

- name: Command something
  community.general.nagios:
    action: command
    command: DISABLE_FAILURE_PREDICTION

