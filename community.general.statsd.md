> MODULE [1mcommunity.general.statsd[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/statsd.py)

  The `statsd' module sends metrics to StatsD.
  For more information, see
  https://statsd-metrics.readthedocs.io/en/latest/.
  Supported metric types are `counter' and `gauge'. Currently
  unupported metric types are `timer', `set', and `gaugedelta'.

[1mOPTIONS[0m (red indicates it is required):

   delta   If the metric is of type `gauge', change the value by
           `delta'.
        default: false
        type: bool

   host    StatsD host (hostname or IP) to send metrics to.
        default: localhost
        type: str

   [1mmetric[0m  The name of the metric.
        type: str

   metric_prefix  The prefix to add to the metric.
        default: ''
        type: str

   [1mmetric_type[0m  The type of metric.
        choices: [counter, gauge]
        type: str

   port    The port on `host' which StatsD is listening on.
        default: 8125
        type: int

   protocol  The transport protocol to send metrics over.
        choices: [udp, tcp]
        default: udp
        type: str

   state   State of the check, only `present' makes sense.
        choices: [present]
        default: present
        type: str

   timeout  Sender timeout, only applicable if `protocol' is `tcp'.
        default: 1.0
        type: float

   [1mvalue[0m   The value of the metric.
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  statsd


[1mAUTHOR[0m: Mark Mercado (@mamercad)

[1mEXAMPLES:[0m
- name: Increment the metric my_counter by 1
  community.general.statsd:
    host: localhost
    port: 9125
    protocol: tcp
    metric: my_counter
    metric_type: counter
    value: 1

- name: Set the gauge my_gauge to 7
  community.general.statsd:
    host: localhost
    port: 9125
    protocol: tcp
    metric: my_gauge
    metric_type: gauge
    value: 7

