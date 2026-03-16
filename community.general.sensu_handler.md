> MODULE [1mcommunity.general.sensu_handler[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sensu_handler.py)

  Manages Sensu handler configuration.
  For more information, refer to the Sensu documentation
  <https://sensuapp.org/docs/latest/reference/handlers.html>.
[1mDEPRECATED: [0m
	Reason: Sensu Core and Sensu Enterprise products have been End of Life since 2019/20.
	Will be removed in: community.general 13.0.0
	Alternatives: Use Sensu Go and its accompanying collection C(sensu.sensu_go).

[1mOPTIONS[0m (red indicates it is required):

   command  The handler command to be executed.
            The event data is passed to the process using STDIN.
            NOTE: the `command' attribute is only required for Pipe
            handlers (that is, handlers configured with `type=pipe').
        default: null
        type: str

   filter  The Sensu event filter (name) to use when filtering events
           for the handler.
        default: null
        type: str

   filters  An array of Sensu event filters (names) to use when
            filtering events for the handler.
            Each array item must be a string.
        default: null
        elements: str
        type: list

   handle_flapping  If events in the flapping state should be handled.
        default: false
        type: bool

   handle_silenced  If events matching one or more silence entries
                    should be handled.
        default: false
        type: bool

   handlers  An array of Sensu event handlers (names) to use for
             events using the handler set.
             NOTE: the `handlers' attribute is only required for
             handler sets (that is, handlers configured with
             `type=set').
        default: null
        elements: str
        type: list

   mutator  The Sensu event mutator (name) to use to mutate event data
            for the handler.
        default: null
        type: str

   [1mname[0m    A unique name for the handler. The name cannot contain
           special characters or spaces.
        type: str

   pipe    The pipe definition scope, used to configure the Sensu
           transport pipe.
           NOTE: the `pipe' attribute is only required for Transport
           handlers (that is, handlers configured with
           `type=transport').
        default: null
        type: dict

   severities  An array of check result severities the handler will
               handle.
               NOTE: event resolution bypasses this filtering.
               Example: [ 'warning', 'critical', 'unknown' ].
        default: null
        elements: str
        type: list

   socket  The socket definition scope, used to configure the TCP/UDP
           handler socket.
           NOTE: the `socket' attribute is only required for TCP/UDP
           handlers (that is, handlers configured with `type=tcp' or
           `type=udp').
        default: null
        type: dict

   state   Whether the handler should be present or not.
        choices: [present, absent]
        default: present
        type: str

   timeout  The handler execution duration timeout in seconds (hard
            stop).
            Only used by pipe and tcp handler types.
        default: 10
        type: int

   type    The handler type.
        choices: [pipe, tcp, udp, transport, set]
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: David Moreau Simard (@dmsimard)

[1mEXAMPLES:[0m
# Configure a handler that sends event data as STDIN (pipe)
- name: Configure IRC Sensu handler
  community.general.sensu_handler:
    name: "irc_handler"
    type: "pipe"
    command: "/usr/local/bin/notify-irc.sh"
    severities:
      - "ok"
      - "critical"
      - "warning"
      - "unknown"
    timeout: 15
  notify:
    - Restart sensu-client
    - Restart sensu-server

# Delete a handler
- name: Delete IRC Sensu handler
  community.general.sensu_handler:
    name: "irc_handler"
    state: "absent"

# Example of a TCP handler
- name: Configure TCP Sensu handler
  community.general.sensu_handler:
    name: "tcp_handler"
    type: "tcp"
    timeout: 30
    socket:
      host: "10.0.1.99"
      port: 4444
  register: handler
  notify:
    - Restart sensu-client
    - Restart sensu-server

- name: Secure Sensu handler configuration file
  ansible.builtin.file:
    path: "{{ handler['file'] }}"
    owner: "sensu"
    group: "sensu"
    mode: "0600"

[1mRETURN VALUES:[0m

   config  Effective handler configuration, when state is present.
        returned: success
        sample:
          command: /usr/local/bin/notify-irc.sh
          name: irc
          type: pipe
        type: dict

   file    Path to the handler configuration file.
        returned: success
        sample: /etc/sensu/conf.d/handlers/irc.json
        type: str

   name    Name of the handler.
        returned: success
        sample: irc
        type: str

