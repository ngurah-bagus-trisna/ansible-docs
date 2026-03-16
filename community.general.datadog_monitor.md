> MODULE [1mcommunity.general.datadog_monitor[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/datadog_monitor.py)

  Manages monitors within Datadog.
  Options as described on https://docs.datadoghq.com/api/.

[1mOPTIONS[0m (red indicates it is required):

   api_host  The URL to the Datadog API. Default value is
             `https://api.datadoghq.com'.
             This value can also be set with the `DATADOG_HOST'
             environment variable.
        default: null
        type: str

   [1mapi_key[0m  Your Datadog API key.
        type: str

   [1mapp_key[0m  Your Datadog app key.
        type: str

   escalation_message  A message to include with a re-notification.
                       Supports the '@username' notification we allow
                       elsewhere.
                       Not applicable if `renotify_interval=none'.
        default: null
        type: str

   evaluation_delay  Time to delay evaluation (in seconds).
                     Effective for sparse values.
        default: null
        type: str

   id      The ID of the alert.
           If set, will be used instead of the name to locate the
           alert.
        default: null
        type: str

   include_tags  Whether notifications from this monitor automatically
                 inserts its triggering tags into the title.
        default: true
        type: bool

   locked  Whether changes to this monitor should be restricted to the
           creator or admins.
        default: false
        type: bool

   [1mname[0m    The name of the alert.
        type: str

   new_host_delay  A positive integer representing the number of
                   seconds to wait before evaluating the monitor for
                   new hosts.
                   This gives the host time to fully initialize.
        default: null
        type: str

   no_data_timeframe  The number of minutes before a monitor will
                      notify when data stops reporting.
                      Must be at least 2x the monitor timeframe for
                      metric alerts or 2 minutes for service checks.
                      If not specified, it defaults to 2x timeframe
                      for metric, 2 minutes for service.
        default: null
        type: str

   notification_message  A message to include with notifications for
                         this monitor.
                         Email notifications can be sent to specific
                         users by using the same '@username' notation
                         as events.
                         Monitor message template variables can be
                         accessed by using double square brackets, in
                         other words `[[' and `]]'.
        default: null
        type: str

   notification_preset_name  Toggles the display of additional content
                             sent in the monitor notification.
        choices: [show_all, hide_query, hide_handles, hide_all]
        default: null
        type: str

   notify_audit  Whether tagged users will be notified on changes to
                 this monitor.
        default: false
        type: bool

   notify_no_data  Whether this monitor will notify when data stops
                   reporting.
        default: false
        type: bool

   priority  Integer from `1' (high) to `5' (low) indicating alert
             severity.
        default: null
        type: int

   query   The monitor query to notify on.
           Syntax varies depending on what type of monitor you are
           creating.
        default: null
        type: str

   renotify_interval  The number of minutes after the last
                      notification before a monitor will re-notify on
                      the current status.
                      It will only re-notify if it is not resolved.
        default: null
        type: str

   renotify_occurrences  The number of times re-notification messages
                         should be sent on the current status at the
                         provided re-notification interval.
        default: null
        type: int

   renotify_statuses  The types of monitor statuses for which
                      re-notification messages are sent.
        choices: [alert, warn, no data]
        default: null
        elements: str
        type: list

   require_full_window  Whether this monitor needs a full window of
                        data before it gets evaluated.
                        We highly recommend you set this to False for
                        sparse metrics, otherwise some evaluations
                        will be skipped.
        default: null
        type: bool

   silenced  Dictionary of scopes to silence, with timestamps or None.
             Each scope will be muted until the given POSIX timestamp
             or forever if the value is None.
        default: null
        type: dict

   [1mstate[0m   The designated state of the monitor.
        choices: [present, absent, mute, unmute]
        type: str

   tags    A list of tags to associate with your monitor when creating
           or updating.
           This can help you categorize and filter monitors.
        default: null
        elements: str
        type: list

   thresholds  A dictionary of thresholds by status.
               Only available for service checks and metric alerts.
               Because each of them can have multiple thresholds, we
               do not define them directly in the query.
               If not specified, it defaults to: `{'ok': 1,
               'critical': 1, 'warning': 1}'.
        default: null
        type: dict

   timeout_h  The number of hours of the monitor not reporting data
              before it will automatically resolve from a triggered
              state.
        default: null
        type: str

   type    The type of the monitor.
           The types `query alert', `trace-analytics alert' and `rum
           alert' were added in community.general 2.1.0.
           The type `composite' was added in community.general 3.4.0.
           The type `event-v2 alert' was added in community.general
           4.8.0.
        choices: [metric alert, service check, event alert, event-v2 alert, process alert, log alert,
          query alert, trace-analytics alert, rum alert, composite]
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

[1mREQUIREMENTS:[0m  datadog


[1mAUTHOR[0m: Sebastian Kornehl (@skornehl)

[1mEXAMPLES:[0m
- name: Create a metric monitor
  community.general.datadog_monitor:
    type: "metric alert"
    name: "Test monitor"
    state: "present"
    renotify_interval: 30
    renotify_occurrences: 1
    renotify_statuses: ["warn"]
    notification_preset_name: "show_all"
    query: "datadog.agent.up.over('host:host1').last(2).count_by_status()"
    notification_message: "Host [[host.name]] with IP [[host.ip]] is failing to report to datadog."
    api_key: "9775a026f1ca7d1c6c5af9d94d9595a4"
    app_key: "87ce4a24b5553d2e482ea8a8500e71b8ad4554ff"

- name: Deletes a monitor
  community.general.datadog_monitor:
    name: "Test monitor"
    state: "absent"
    api_key: "9775a026f1ca7d1c6c5af9d94d9595a4"
    app_key: "87ce4a24b5553d2e482ea8a8500e71b8ad4554ff"

- name: Mutes a monitor
  community.general.datadog_monitor:
    name: "Test monitor"
    state: "mute"
    silenced: '{"*":None}'
    api_key: "9775a026f1ca7d1c6c5af9d94d9595a4"
    app_key: "87ce4a24b5553d2e482ea8a8500e71b8ad4554ff"

- name: Unmutes a monitor
  community.general.datadog_monitor:
    name: "Test monitor"
    state: "unmute"
    api_key: "9775a026f1ca7d1c6c5af9d94d9595a4"
    app_key: "87ce4a24b5553d2e482ea8a8500e71b8ad4554ff"

- name: Use datadoghq.eu platform instead of datadoghq.com
  community.general.datadog_monitor:
    name: "Test monitor"
    state: "absent"
    api_host: https://api.datadoghq.eu
    api_key: "9775a026f1ca7d1c6c5af9d94d9595a4"
    app_key: "87ce4a24b5553d2e482ea8a8500e71b8ad4554ff"

