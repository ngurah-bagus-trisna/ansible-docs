> MODULE [1mcommunity.general.datadog_downtime[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/datadog_downtime.py)

  Manages downtimes within Datadog.
  Options as described on
  https://docs.datadoghq.com/api/v1/downtimes/.

[1mOPTIONS[0m (red indicates it is required):

   api_host  The URL to the Datadog API.
             This value can also be set with the `DATADOG_HOST'
             environment variable.
        default: https://api.datadoghq.com
        type: str

   [1mapi_key[0m  Your Datadog API key.
        type: str

   [1mapp_key[0m  Your Datadog app key.
        type: str

   downtime_message  A message to include with notifications for this
                     downtime.
                     Email notifications can be sent to specific users
                     by using the same "@username" notation as events.
        default: null
        type: str

   end     POSIX timestamp to end the downtime. If not provided, the
           downtime is in effect until you cancel it.
        default: null
        type: int

   id      The identifier of the downtime.
           If empty, a new downtime gets created, otherwise it is
           either updated or deleted depending of the `state'.
           To keep your playbook idempotent, you should save the
           identifier in a file and read it in a lookup.
        default: null
        type: int

   monitor_id  The ID of the monitor to mute. If not provided, the
               downtime applies to all monitors.
        default: null
        type: int

   monitor_tags  A list of monitor tags to which the downtime applies.
                 The resulting downtime applies to monitors that match
                 ALL provided monitor tags.
        default: null
        elements: str
        type: list

   rrule   The `RRULE' standard for defining recurring events.
           For example, to have a recurring event on the first day of
           each month, select a type of rrule and set the `FREQ' to
           `MONTHLY' and `BYMONTHDAY' to `1'.
           Most common rrule options from the iCalendar Spec are
           supported.
           Attributes specifying the duration in `RRULE' are not
           supported (for example `DTSTART', `DTEND', `DURATION').
        default: null
        type: str

   scope   A list of scopes to which the downtime applies.
           The resulting downtime applies to sources that matches ALL
           provided scopes.
        default: null
        elements: str
        type: list

   start   POSIX timestamp to start the downtime. If not provided, the
           downtime starts the moment it is created.
        default: null
        type: int

   state   The designated state of the downtime.
        choices: [present, absent]
        default: present
        type: str

   timezone  The timezone for the downtime.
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

[1mREQUIREMENTS:[0m  datadog-api-client, Python 3.6+


[1mAUTHOR[0m: Datadog (@Datadog)

[1mEXAMPLES:[0m
- name: Create a downtime
  register: downtime_var
  community.general.datadog_downtime:
    state: present
    monitor_tags:
      - "foo:bar"
    downtime_message: "Downtime for foo:bar"
    scope: "test"
    api_key: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    app_key: "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"
    # Lookup the id in the file and ignore errors if the file doesn't exits, so downtime gets created
    id: "{{ lookup('file', inventory_hostname ~ '_downtime_id.txt', errors='ignore') }}"
- name: Save downtime id to file for later updates and idempotence
  delegate_to: localhost
  copy:
    content: "{{ downtime.downtime.id }}"
    dest: "{{ inventory_hostname ~ '_downtime_id.txt' }}"

[1mRETURN VALUES:[0m

   downtime  The downtime returned by the API.
        returned: always
        sample:
          active: true
          canceled: null
          creator_id: 1445416
          disabled: false
          downtime_type: 2
          end: null
          id: 1055751000
          message: Downtime for foo:bar
          monitor_id: null
          monitor_tags:
          - foo:bar
          parent_id: null
          recurrence: null
          scope:
          - test
          start: 1607015009
          timezone: UTC
          updater_id: null
        type: dict

