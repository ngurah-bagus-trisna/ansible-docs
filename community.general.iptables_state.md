> MODULE [1mcommunity.general.iptables_state[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/iptables_state.py)

  `iptables' is used to set up, maintain, and inspect the tables of IP
  packet filter rules in the Linux kernel.
  This module handles the saving and/or loading of rules. This is the
  same as the behaviour of the `iptables-save' and `iptables-restore'
  (or `ip6tables-save' and `ip6tables-restore' for IPv6) commands
  which this module uses internally.
  Modifying the state of the firewall remotely may lead to loose
  access to the host in case of mistake in new ruleset. This module
  embeds a rollback feature to avoid this, by telling the host to
  restore previous rules if a cookie is still there after a given
  delay, and all this time telling the controller to try to remove
  this cookie on the host through a new connection.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   counters  Save or restore the values of all packet and byte
             counters.
             When `true', the module is not idempotent.
        default: false
        type: bool

   ip_version  Which version of the IP protocol this module should
               apply to.
        choices: [ipv4, ipv6]
        default: ipv4
        type: str

   modprobe  Specify the path to the `modprobe' program internally
             used by iptables related commands to load kernel modules.
             By default, `/proc/sys/kernel/modprobe' is inspected to
             determine the executable's path.
        default: null
        type: path

   noflush  For `state=restored', ignored otherwise.
            If `false', restoring iptables rules from a file flushes
            (deletes) all previous contents of the respective
            table(s). If `true', the previous rules are left untouched
            (but policies are updated anyway, for all built-in
            chains).
        default: false
        type: bool

   [1mpath[0m    The file the iptables state should be saved to.
           The file the iptables state should be restored from.
        type: path

   [1mstate[0m   Whether the firewall state should be saved (into a file) or
           restored (from a file).
        choices: [saved, restored]
        type: str

   table   When `state=restored', restore only the named table even if
           the input file contains other tables. Fail if the named
           table is not declared in the file.
           When `state=saved', restrict output to the specified table.
           If not specified, output includes all active tables.
        choices: [filter, nat, mangle, raw, security]
        default: null
        type: str

   wait    Wait N seconds for the xtables lock to prevent instant
           failure in case multiple instances of the program are
           running concurrently.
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

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller.
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword.
        support: full

[1mNOTES:[0m
      * The rollback feature is not a module option and depends
        on task's attributes. To enable it, the module must be
        played asynchronously, in other words by setting task
        attributes `poll' to `0', and `async' to a value less or
        equal to `ANSIBLE_TIMEOUT'. If `async' is greater, the
        rollback will still happen if it shall happen, but you
        will experience a connection timeout instead of more
        relevant info returned by the module after its failure.

[1mREQUIREMENTS:[0m  iptables, ip6tables


[1mAUTHOR[0m: quidame (@quidame)

[1mEXAMPLES:[0m
# This will apply to all loaded/active IPv4 tables.
- name: Save current state of the firewall in system file
  community.general.iptables_state:
    state: saved
    path: /etc/sysconfig/iptables

# This will apply only to IPv6 filter table.
- name: save current state of the firewall in system file
  community.general.iptables_state:
    ip_version: ipv6
    table: filter
    state: saved
    path: /etc/iptables/rules.v6

# This will load a state from a file, with a rollback in case of access loss
- name: restore firewall state from a file
  community.general.iptables_state:
    state: restored
    path: /run/iptables.apply
  async: "{{ ansible_timeout }}"
  poll: 0

# This will load new rules by appending them to the current ones
- name: restore firewall state from a file
  community.general.iptables_state:
    state: restored
    path: /run/iptables.apply
    noflush: true
  async: "{{ ansible_timeout }}"
  poll: 0

# This will only retrieve information
- name: get current state of the firewall
  community.general.iptables_state:
    state: saved
    path: /tmp/iptables
  check_mode: true
  changed_when: false
  register: iptables_state

- name: show current state of the firewall
  ansible.builtin.debug:
    var: iptables_state.initial_state

[1mRETURN VALUES:[0m

   applied  Whether or not the wanted state has been successfully
            restored.
        returned: always
        sample: true
        type: bool

   initial_state  The current state of the firewall when module
                  starts.
        elements: str
        returned: always
        sample: ['# Generated by xtables-save v1.8.2', '*filter', ':INPUT ACCEPT [0:0]', ':FORWARD
            ACCEPT [0:0]', ':OUTPUT ACCEPT [0:0]', COMMIT, '# Completed']
        type: list

   restored  The state the module restored, whenever it is finally
             applied or not.
        elements: str
        returned: always
        sample: ['# Generated by xtables-save v1.8.2', '*filter', ':INPUT DROP [0:0]', ':FORWARD DROP
            [0:0]', ':OUTPUT ACCEPT [0:0]', '-A INPUT -m conntrack --ctstate RELATED,ESTABLISHED
            -j ACCEPT', -A INPUT -m conntrack --ctstate INVALID -j DROP, -A INPUT -i lo -j
            ACCEPT, -A INPUT -p icmp -j ACCEPT, -A INPUT -p tcp -m tcp --dport 22 -j ACCEPT,
          COMMIT, '# Completed']
        type: list

   saved   The iptables state the module saved.
        elements: str
        returned: always
        sample: ['# Generated by xtables-save v1.8.2', '*filter', ':INPUT ACCEPT [0:0]', ':FORWARD
            DROP [0:0]', ':OUTPUT ACCEPT [0:0]', COMMIT, '# Completed']
        type: list

   tables  The iptables on the system before the module has run,
           separated by table.
           If the option `table' is used, only this table is included.
        returned: always
        sample: "{\n  \"filter\": [\n    \":INPUT ACCEPT\",\n    \":FORWARD ACCEPT\",\n    \":OUTPUT
          ACCEPT\",\n    \"-A INPUT -i lo -j ACCEPT\",\n    \"-A INPUT -p icmp -j ACCEPT\",\n
          \   \"-A INPUT -p tcp -m tcp --dport 22 -j ACCEPT\",\n    \"-A INPUT -j REJECT --reject-with
          icmp-host-prohibited\"\n  ],\n  \"nat\": [\n    \":PREROUTING ACCEPT\",\n    \":INPUT
          ACCEPT\",\n    \":OUTPUT ACCEPT\",\n    \":POSTROUTING ACCEPT\"\n  ]\n}"
        type: dict
        contains:

           table  Policies and rules for all chains of the named
                  table.
          elements: str
          type: list

