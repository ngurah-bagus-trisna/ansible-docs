> MODULE [1mcommunity.general.syslogger[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/syslogger.py)

  Uses syslog to add log entries to the host.

[1mOPTIONS[0m (red indicates it is required):

   facility  Set the log facility.
        choices: [kern, user, mail, daemon, auth, lpr, news, uucp, cron, syslog, local0, local1, local2,
          local3, local4, local5, local6, local7]
        default: daemon
        type: str

   ident   Specify the name of application name which is sending the
           log to syslog.
        default: ansible_syslogger
        type: str

   log_pid  Log the PID in brackets.
        default: false
        type: bool

   [1mmsg[0m     This is the message to place in syslog.
        type: str

   priority  Set the log priority.
        choices: [emerg, alert, crit, err, warning, notice, info, debug]
        default: info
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

[1mAUTHOR[0m: Tim Rightnour (@garbled1)

[1mEXAMPLES:[0m
- name: Simple Usage
  community.general.syslogger:
    msg: "I will end up as daemon.info"

- name: Send a log message with err priority and user facility with log_pid
  community.general.syslogger:
    msg: "Hello from Ansible"
    priority: "err"
    facility: "user"
    log_pid: true

- name: Specify the name of application which is sending log message
  community.general.syslogger:
    ident: "MyApp"
    msg: "I want to believe"
    priority: "alert"

[1mRETURN VALUES:[0m

   facility  Syslog facility.
        returned: always
        sample: info
        type: str

   ident   Name of application sending the message to log.
        returned: always
        sample: ansible_syslogger
        type: str

   log_pid  Log PID status.
        returned: always
        sample: true
        type: bool

   msg     Message sent to syslog.
        returned: always
        sample: Hello from Ansible
        type: str

   priority  Priority level.
        returned: always
        sample: daemon
        type: str

