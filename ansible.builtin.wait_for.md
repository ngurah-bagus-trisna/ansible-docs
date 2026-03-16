> MODULE [1mansible.builtin.wait_for[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/wait_for.py)

  You can wait for a set amount of time `timeout', this is the default
  if nothing is specified or just `timeout' is specified. This does
  not produce an error.
  Waiting for a port to become available is useful for when services
  are not immediately available after their init scripts return which
  is true of certain Java application servers.
  It is also useful when starting guests with the
  community.libvirt.virt module and needing to pause until they are
  ready.
  This module can also be used to wait for a regex match a string to
  be present in a file.
  In Ansible 1.6 and later, this module can also be used to wait for a
  file to be available or absent on the filesystem.
  In Ansible 1.8 and later, this module can also be used to wait for
  active connections to be closed before continuing, useful if a node
  is being rotated out of a load balancer pool.
  For Windows targets, use the ansible.windows.win_wait_for module
  instead.

[1mOPTIONS[0m (red indicates it is required):

   active_connection_states  The list of TCP connection states which
                             are counted as active connections.
        default: [ESTABLISHED, FIN_WAIT1, FIN_WAIT2, SYN_RECV, SYN_SENT, TIME_WAIT]
        elements: str
        type: list

   connect_timeout  Maximum number of seconds to wait for a connection
                    to happen before closing and retrying.
        default: 5
        type: int

   delay   Number of seconds to wait before starting to poll.
        default: 0
        type: int

   exclude_hosts  List of hosts or IPs to ignore when looking for
                  active TCP connections for `drained' state.
        default: null
        elements: str
        type: list

   host    A resolvable hostname or IP address to wait for.
        default: 127.0.0.1
        type: str

   msg     This overrides the normal error message from a failure to
           meet the required conditions.
        default: null
        type: str

   path    Path to a file on the filesystem that must exist before
           continuing.
           `path' and `port' are mutually exclusive parameters.
        default: null
        type: path

   port    Port number to poll.
           `path' and `port' are mutually exclusive parameters.
        default: null
        type: int

   search_regex  Can be used to match a string in either a file or a
                 socket connection.
                 Defaults to a multiline regex.
                 When inspecting a system log file and a static
                 string, remember that Ansible by default logs its own
                 actions there; see the notes and examples for
                 information.
        default: null
        type: str

   sleep   Number of seconds to sleep between checks.
           Before Ansible 2.3 this was hardcoded to 1 second.
        default: 1
        type: int

   state   Either `present', `started', or `stopped', `absent', or
           `drained'.
           When checking a port `started' will ensure the port is
           open, `stopped' will check that it is closed, `drained'
           will check for active connections.
           When checking for a file or a search string `present' or
           `started' will ensure that the file or string is present
           before continuing, `absent' will check that file is absent
           or removed.
        choices: [absent, drained, present, started, stopped]
        default: started
        type: str

   timeout  Maximum number of seconds to wait for, when used with
            another condition it will force an error.
            When used without other conditions it is equivalent of
            just sleeping.
        default: 300
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * Under some circumstances when using mandatory access
        control, a path may always be treated as being absent
        even if it exists, but can't be modified or created by
        the remote user either.
      * When waiting for a path, symbolic links will be
        followed.  Many other modules that manipulate files do
        not follow symbolic links, so operations on the path
        using other modules may not work exactly as expected.
      * When searching a static string within a system log file,
        it is important to account for potential self-matching
        against log entries generated by the Ansible modules.
        To prevent this, add a regular expression construct into
        the search string. For example, to match a literal
        string 'this thing', one could use a regular expression
        like 'this t[h]ing'.

[1mSEE ALSO:[0m
      * Module ansible.builtin.wait_for_connection
           The official documentation on the
           ansible.builtin.wait_for_connection module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/wait_for_connection_module.html
      * Module ansible.windows.win_wait_for
      * Module community.windows.win_wait_for_process

[1mAUTHOR[0m: Jeroen Hoekx (@jhoekx), John Jarvis (@jarv), Andrii Radyk (@AnderEnder)

[1mEXAMPLES:[0m
- name: Sleep for 300 seconds and continue with play
  ansible.builtin.wait_for:
    timeout: 300
  delegate_to: localhost

- name: Wait for port 8000 to become open on the host, don't start checking for 10 seconds
  ansible.builtin.wait_for:
    port: 8000
    delay: 10

- name: Waits for port 8000 of any IP to close active connections, don't start checking for 10 seconds
  ansible.builtin.wait_for:
    host: 0.0.0.0
    port: 8000
    delay: 10
    state: drained

- name: Wait for port 8000 of any IP to close active connections, ignoring connections for specified hosts
  ansible.builtin.wait_for:
    host: 0.0.0.0
    port: 8000
    state: drained
    exclude_hosts: 10.2.1.2,10.2.1.3

- name: Wait until the file /tmp/foo is present before continuing
  ansible.builtin.wait_for:
    path: /tmp/foo

- name: Wait until the string "completed" is in the file /tmp/foo before continuing
  ansible.builtin.wait_for:
    path: /tmp/foo
    search_regex: completed

- name: Wait until the string "tomcat up" is in syslog, use regex character set to avoid self match
  ansible.builtin.wait_for:
    path: /var/log/syslog
    search_regex: 'tomcat [u]p'

- name: Wait until regex pattern matches in the file /tmp/foo and print the matched group
  ansible.builtin.wait_for:
    path: /tmp/foo
    search_regex: completed (?P<task>\w+)
  register: waitfor
- ansible.builtin.debug:
    msg: Completed {{ waitfor['match_groupdict']['task'] }}

- name: Wait until the lock file is removed
  ansible.builtin.wait_for:
    path: /var/lock/file.lock
    state: absent

- name: Wait until the process is finished and pid was destroyed
  ansible.builtin.wait_for:
    path: /proc/3466/status
    state: absent

- name: Output customized message when failed
  ansible.builtin.wait_for:
    path: /tmp/foo
    state: present
    msg: Timeout to find file /tmp/foo

# Do not assume the inventory_hostname is resolvable and delay 10 seconds at start
- name: Wait 300 seconds for port 22 to become open and contain "OpenSSH"
  ansible.builtin.wait_for:
    port: 22
    host: '{{ (ansible_ssh_host|default(ansible_host))|default(inventory_hostname) }}'
    search_regex: OpenSSH
    delay: 10
    timeout: 300
  delegate_to: localhost

# Same as above but using config lookup for the target,
# most plugins use 'remote_addr', but ssh uses 'host'
- name: Wait 300 seconds for port 22 to become open and contain "OpenSSH"
  ansible.builtin.wait_for:
    port: 22
    host: "{{ lookup('config', 'host', plugin_name='ssh', plugin_type='connection') }}"
    search_regex: OpenSSH
    delay: 10
    timeout: 300
  delegate_to: localhost

[1mRETURN VALUES:[0m

   elapsed  The number of seconds that elapsed while waiting
        returned: always
        sample: 23
        type: int

   match_groupdict  Dictionary containing all the named subgroups of
                    the match, keyed by the subgroup name, as returned
                    by
                    https://docs.python.org/3/library/re.html#re.Match.groupdict
        returned: always
        sample:
          group: match
        type: dict

   match_groups  Tuple containing all the subgroups of the match as
                 returned by
                 https://docs.python.org/3/library/re.html#re.Match.groups
        returned: always
        sample: [match 1, match 2]
        type: list

