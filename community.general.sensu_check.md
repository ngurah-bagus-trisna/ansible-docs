> MODULE [1mcommunity.general.sensu_check[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sensu_check.py)

  Manage the checks that should be run on a machine by [4mSensu[0m.
  Most options do not have a default and will not be added to the
  check definition unless specified.
  All defaults except `path', `state', `backup' and `metric' are not
  managed by this module, they are simply specified for your
  convenience.
[1mDEPRECATED: [0m
	Reason: Sensu Core and Sensu Enterprise products have been End of Life since 2019/20.
	Will be removed in: community.general 13.0.0
	Alternatives: Use Sensu Go and its accompanying collection C(sensu.sensu_go).

[1mOPTIONS[0m (red indicates it is required):

   aggregate  Classifies the check as an aggregate check, making it
              available using the aggregate API.
              Default is `false'.
        default: null
        type: bool

   backup  Create a backup file (if yes), including the timestamp
           information so you can get the original file back if you
           somehow clobbered it incorrectly.
        default: false
        type: bool

   command  Path to the sensu check to run (not required when
            `state=absent').
        default: null
        type: str

   custom  A hash/dictionary of custom parameters for mixing to the
           configuration.
           You cannot rewrite other module parameters using this.
        default: null
        type: dict

   dependencies  Other checks this check depends on, if dependencies
                 fail handling of this check will be disabled.
        default: null
        elements: str
        type: list

   handle  Whether the check should be handled or not.
           Default is `false'.
        default: null
        type: bool

   handlers  List of handlers to notify when the check fails.
        default: null
        elements: str
        type: list

   high_flap_threshold  The high threshold for flap detection.
        default: null
        type: int

   interval  Check interval in seconds.
        default: null
        type: int

   low_flap_threshold  The low threshold for flap detection.
        default: null
        type: int

   metric  Whether the check is a metric.
        default: false
        type: bool

   [1mname[0m    The name of the check.
           This is the key that is used to determine whether a check
           exists.
        type: str

   occurrences  Number of event occurrences before the handler should
                take action.
                If not specified, defaults to 1.
        default: null
        type: int

   path    Path to the JSON file of the check to be added/removed.
           Will be created if it does not exist (unless
           `state=absent').
           The parent folders need to exist when `state=present',
           otherwise an error will be thrown.
        default: /etc/sensu/conf.d/checks.json
        type: str

   publish  Whether the check should be scheduled at all.
            You can still issue it using the sensu API.
            Default is `false'.
        default: null
        type: bool

   refresh  Number of seconds handlers should wait before taking
            second action.
        default: null
        type: int

   source  The check source, used to create a JIT Sensu client for an
           external resource (for example a network switch).
        default: null
        type: str

   standalone  Whether the check should be scheduled by the sensu
               client or server.
               This option obviates the need for specifying the
               `subscribers' option.
               Default is `false'.
        default: null
        type: bool

   state   Whether the check should be present or not.
        choices: [present, absent]
        default: present
        type: str

   subdue_begin  When to disable handling of check failures.
        default: null
        type: str

   subdue_end  When to enable handling of check failures.
        default: null
        type: str

   subscribers  List of subscribers/channels this check should run
                for.
                See sensu_subscribers to subscribe a machine to a
                channel.
        default: null
        elements: str
        type: list

   timeout  Timeout for the check.
            If not specified, it defaults to 10.
        default: null
        type: int

   ttl     Time to live in seconds until the check is considered
           stale.
        default: null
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

[1mAUTHOR[0m: Anders Ingemann (@andsens)

[1mEXAMPLES:[0m
# Fetch metrics about the CPU load every 60 seconds,
# the sensu server has a handler called 'relay' which forwards stats to graphite
- name: Get cpu metrics
  community.general.sensu_check:
    name: cpu_load
    command: /etc/sensu/plugins/system/cpu-mpstat-metrics.rb
    metric: true
    handlers: relay
    subscribers: common
    interval: 60

# Check whether nginx is running
- name: Check nginx process
  community.general.sensu_check:
    name: nginx_running
    command: /etc/sensu/plugins/processes/check-procs.rb -f /var/run/nginx.pid
    handlers: default
    subscribers: nginx
    interval: 60

# Stop monitoring the disk capacity.
# Note that the check will still show up in the sensu dashboard,
# to remove it completely you need to issue a DELETE request to the sensu api.
- name: Check disk
  community.general.sensu_check:
    name: check_disk_capacity
    state: absent

