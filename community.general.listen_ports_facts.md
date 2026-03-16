> MODULE [1mcommunity.general.listen_ports_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/listen_ports_facts.py)

  Gather facts on processes listening on TCP and UDP ports using the
  `netstat' or `ss' commands.
  This module currently supports Linux only.

[1mOPTIONS[0m (red indicates it is required):

   command  Override which command to use for fetching listen ports.
            By default module will use first found supported command
            on the system (in alphanumerical order).
        choices: [netstat, ss]
        default: null
        type: str

   include_non_listening  Show both listening and non-listening
                          sockets (for TCP this means established
                          connections).
                          Adds the return values
                          `ansible_facts.tcp_listen[].state',
                          `ansible_facts.udp_listen[].state',
                          `ansible_facts.tcp_listen[].foreign_address',
                          and
                          `ansible_facts.udp_listen[].foreign_address'
                          to the returned facts.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts.
        support: full

[1mNOTES:[0m
      * `ss' returns all processes for each listen address and
        port.
      * This plugin will return each of them, so multiple
        entries for the same listen address and port are likely
        in results.

[1mREQUIREMENTS:[0m  netstat or ss


[1mAUTHOR[0m: Nathan Davison (@ndavison)

[1mEXAMPLES:[0m
- name: Gather facts on listening ports
  community.general.listen_ports_facts:

- name: TCP whitelist violation
  ansible.builtin.debug:
    msg: TCP port {{ item.port }} by pid {{ item.pid }} violates the whitelist
  vars:
    tcp_listen_violations: "{{ ansible_facts.tcp_listen | selectattr('port', 'in', tcp_whitelist) | list }}"
    tcp_whitelist:
      - 22
      - 25
  loop: "{{ tcp_listen_violations }}"

- name: List TCP ports
  ansible.builtin.debug:
    msg: "{{ ansible_facts.tcp_listen  | map(attribute='port') | sort | list }}"

- name: List UDP ports
  ansible.builtin.debug:
    msg: "{{ ansible_facts.udp_listen | map(attribute='port') | sort | list }}"

- name: List all ports
  ansible.builtin.debug:
    msg: "{{ (ansible_facts.tcp_listen + ansible_facts.udp_listen) | map(attribute='port') | unique | sort | list }}"

- name: Gather facts on all ports and override which command to use
  community.general.listen_ports_facts:
    command: 'netstat'
    include_non_listening: true

[1mRETURN VALUES:[0m

   ansible_facts  Dictionary containing details of TCP and UDP ports
                  with listening servers.
        returned: always
        type: complex
        contains:

           tcp_listen  A list of processes that are listening on a TCP
                       port.
          returned: if TCP servers were found
          type: list
          contains:

             address  The address the server is listening on.
            returned: always
            sample: 0.0.0.0
            type: str

             foreign_address  The address of the remote end of the
                              socket.
            returned: if `include_non_listening=true'
            sample: 10.80.0.1
            type: str
            added in: version 5.4.0 of community.general

             name  The name of the listening process.
            returned: if user permissions allow
            sample: mysqld
            type: str

             pid  The pid of the listening process.
            returned: always
            sample: 1223
            type: int

             port  The port the server is listening on.
            returned: always
            sample: 3306
            type: int

             protocol  The network protocol of the server.
            returned: always
            sample: tcp
            type: str

             state  The state of the socket.
            returned: if `include_non_listening=true'
            sample: ESTABLISHED
            type: str
            added in: version 5.4.0 of community.general

             stime  The start time of the listening process.
            returned: always
            sample: Thu Feb  2 13:29:45 2017
            type: str

             user  The user who is running the listening process.
            returned: always
            sample: mysql
            type: str

           udp_listen  A list of processes that are listening on a UDP
                       port.
          returned: if UDP servers were found
          type: list
          contains:

             address  The address the server is listening on.
            returned: always
            sample: 0.0.0.0
            type: str

             foreign_address  The address of the remote end of the
                              socket.
            returned: if `include_non_listening=true'
            sample: 10.80.0.1
            type: str
            added in: version 5.4.0 of community.general

             name  The name of the listening process.
            returned: if user permissions allow
            sample: rsyslogd
            type: str

             pid  The pid of the listening process.
            returned: always
            sample: 609
            type: int

             port  The port the server is listening on.
            returned: always
            sample: 514
            type: int

             protocol  The network protocol of the server.
            returned: always
            sample: udp
            type: str

             state  The state of the socket. UDP is a connectionless
                    protocol. Shows UCONN or ESTAB.
            returned: if `include_non_listening=true'
            sample: UCONN
            type: str
            added in: version 5.4.0 of community.general

             stime  The start time of the listening process.
            returned: always
            sample: Thu Feb  2 13:29:45 2017
            type: str

             user  The user who is running the listening process.
            returned: always
            sample: root
            type: str

