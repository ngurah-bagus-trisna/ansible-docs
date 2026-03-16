> MODULE [1mcommunity.general.supervisorctl[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/supervisorctl.py)

  Manage the state of a program or group of programs managed by
  `supervisord'.

[1mOPTIONS[0m (red indicates it is required):

   config  The supervisor configuration file path.
        default: null
        type: path

   [1mname[0m    The name of the supervisord program or group to manage.
           The name will be taken as group name when it ends with a
           colon `:'.
           If `name=all', all programs and program groups will be
           managed.
        type: str

   password  Password to use for authentication.
        default: null
        type: str

   server_url  URL on which supervisord server is listening.
        default: null
        type: str

   signal  The signal to send to the program/group, when combined with
           the 'signalled' state. Required when l(state=signalled).
        default: null
        type: str

   [1mstate[0m   The desired state of program/group.
        choices: [present, started, stopped, restarted, absent, signalled]
        type: str

   stop_before_removing  Use `stop_before_removing=true' to stop the
                         program/group before removing it.
        default: false
        type: bool

   supervisorctl_path  Path to `supervisorctl' executable.
        default: null
        type: path

   username  Username to use for authentication.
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

[1mNOTES:[0m
      * When `state=present', the module will call
        `supervisorctl reread' then `supervisorctl add' if the
        program/group does not exist.
      * When `state=restarted', the module will call
        `supervisorctl update' then call `supervisorctl
        restart'.
      * When `state=absent', the module will call `supervisorctl
        reread' then `supervisorctl remove' to remove the target
        program/group. If the program/group is still running,
        the action will fail. If you want to stop the
        program/group before removing, use
        `stop_before_removing=true'.

[1mREQUIREMENTS:[0m  supervisorctl


[1mAUTHOR[0m: Matt Wright (@mattupstate), Aaron Wang (@inetfuture) <inetfuture@gmail.com>

[1mEXAMPLES:[0m
- name: Manage the state of program to be in started state
  community.general.supervisorctl:
    name: my_app
    state: started

- name: Manage the state of program group to be in started state
  community.general.supervisorctl:
    name: 'my_apps:'
    state: started

- name: Restart my_app, reading supervisorctl configuration from a specified file
  community.general.supervisorctl:
    name: my_app
    state: restarted
    config: /var/opt/my_project/supervisord.conf

- name: Restart my_app, connecting to supervisord with credentials and server URL
  community.general.supervisorctl:
    name: my_app
    state: restarted
    username: test
    password: testpass
    server_url: http://localhost:9001

- name: Send a signal to my_app via supervisorctl
  community.general.supervisorctl:
    name: my_app
    state: signalled
    signal: USR1

- name: Restart all programs and program groups
  community.general.supervisorctl:
    name: all
    state: restarted

