> MODULE [1mansible.builtin.cron[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/cron.py)

  Use this module to manage crontab and environment variables entries.
  This module allows you to create environment variables and named
  crontab entries, update, or delete them.
  When crontab jobs are managed: the module includes one line with the
  description of the crontab entry `"#Ansible: <name>"' corresponding
  to the `name' passed to the module, which is used by future
  ansible/module calls to find/check the state. The `name' parameter
  should be unique, and changing the `name' value will result in a new
  cron task being created (or a different one being removed).
  When environment variables are managed, no comment line is added,
  but, when the module needs to find/check the state, it uses the
  `name' parameter to find the environment variable definition line.
  When using symbols such as `%', they must be properly escaped.

[1mOPTIONS[0m (red indicates it is required):

   backup  If set, create a backup of the crontab before it is
           modified. The location of the backup is returned in the
           `backup_file' variable by this module.
        default: false
        type: bool

   cron_file  If specified, uses this file instead of an individual
              user's crontab. The assumption is that this file is
              exclusively managed by the module, do not use if the
              file contains multiple entries, NEVER use for
              /etc/crontab.
              If this is a relative path, it is interpreted with
              respect to `/etc/cron.d'.
              Many Linux distros expect (and some require) the
              filename portion to consist solely of upper- and
              lower-case letters, digits, underscores, and hyphens.
              Using this parameter requires you to specify the `user'
              as well, unless `state=absent'.
              Either this parameter or `name' is required.
        default: null
        type: path

   day     Day of the month the job should run (`1-31', `*', `*/2',
           and so on).
           Cannot be combined with `special_time'.
        aliases: [dom]
        default: '*'
        type: str

   disabled  If the job should be disabled (commented out) in the
             crontab.
             Only has effect if `state=present'.
        default: false
        type: bool

   env     If set, manages a crontab's environment variable.
           New variables are added on top of crontab.
           `name' and `value' parameters are the name and the value of
           environment variable.
        default: false
        type: bool

   hour    Hour when the job should run (`0-23', `*', `*/2', and so
           on).
           Cannot be combined with `special_time'.
        default: '*'
        type: str

   insertafter  Used with `state=present' and `env'.
                If specified, the environment variable will be
                inserted after the declaration of specified
                environment variable.
        default: null
        type: str

   insertbefore  Used with `state=present' and `env'.
                 If specified, the environment variable will be
                 inserted before the declaration of specified
                 environment variable.
        default: null
        type: str

   job     The command to execute or, if `env' is set, the value of
           environment variable.
           The command should not contain line breaks.
           Required if `state=present'.
        aliases: [value]
        default: null
        type: str

   minute  Minute when the job should run (`0-59', `*', `*/2', and so
           on).
           Cannot be combined with `special_time'.
        default: '*'
        type: str

   month   Month of the year the job should run (`JAN-DEC' or `1-12',
           `*', `*/2', and so on).
           Cannot be combined with `special_time'.
        default: '*'
        type: str

   [1mname[0m    Description of a crontab entry or, if `env' is set, the
           name of environment variable.
           This parameter is always required as of ansible-core 2.12.
        type: str

   special_time  Special time specification nickname.
                 Cannot be combined with `minute', `hour', `day',
                 `month' or `weekday'.
        choices: [annually, daily, hourly, monthly, reboot, weekly, yearly]
        default: null
        type: str

   state   Whether to ensure the job or environment variable is
           present or absent.
        choices: [absent, present]
        default: present
        type: str

   user    The specific user whose crontab should be modified.
           When unset, this parameter defaults to the current user.
        default: null
        type: str

   weekday  Day of the week that the job should run (`SUN-SAT' or
            `0-6', `*', and so on).
            Cannot be combined with `special_time'.
        aliases: [dow]
        default: '*'
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: full

[1mNOTES:[0m
      * If you are experiencing permissions issues with cron and
        MacOS, you should see the official MacOS documentation
        for further information.

[1mREQUIREMENTS:[0m  cron (any 'vixie cron' conformant variant, like
        cronie)


[1mAUTHOR[0m: Dane Summers (@dsummersl), Mike Grozak (@rhaido), Patrick Callahan (@dirtyharrycallahan), Evan Kaufman (@EvanK), Luca Berruti (@lberruti)

[1mEXAMPLES:[0m
- name: Ensure a job that runs at 2 and 5 exists. Creates an entry like "0 5,2 * * ls -alh > /dev/null"
  ansible.builtin.cron:
    name: "check dirs"
    minute: "0"
    hour: "5,2"
    job: "ls -alh > /dev/null"

- name: 'Ensure an old job is no longer present. Removes any job that is prefixed by "#Ansible: an old job" from the crontab'
  ansible.builtin.cron:
    name: "an old job"
    state: absent

- name: Creates an entry like "@reboot /some/job.sh"
  ansible.builtin.cron:
    name: "a job for reboot"
    special_time: reboot
    job: "/some/job.sh"

- name: Creates an entry like "PATH=/opt/bin" on top of crontab
  ansible.builtin.cron:
    name: PATH
    env: yes
    job: /opt/bin

- name: Creates an entry like "APP_HOME=/srv/app" and insert it after PATH declaration
  ansible.builtin.cron:
    name: APP_HOME
    env: yes
    job: /srv/app
    insertafter: PATH

- name: Creates a cron file under /etc/cron.d
  ansible.builtin.cron:
    name: yum autoupdate
    weekday: "2"
    minute: "0"
    hour: "12"
    user: root
    job: "YUMINTERACTIVE=0 /usr/sbin/yum-autoupdate"
    cron_file: ansible_yum-autoupdate

- name: Removes a cron file from under /etc/cron.d
  ansible.builtin.cron:
    name: "yum autoupdate"
    cron_file: ansible_yum-autoupdate
    state: absent

- name: Removes "APP_HOME" environment variable from crontab
  ansible.builtin.cron:
    name: APP_HOME
    env: yes
    state: absent

