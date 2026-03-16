> MODULE [1mcommunity.general.monit[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/monit.py)

  Manage the state of a program monitored using Monit.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    The name of the `monit' program/process to manage.
        type: str

   [1mstate[0m   The state of service.
        choices: [present, started, stopped, restarted, monitored, unmonitored, reloaded]
        type: str

   timeout  If there are pending actions for the service monitored by
            monit, then Ansible will check for up to this many seconds
            to verify the requested action has been performed. Ansible
            will sleep for five seconds between each check.
        default: 300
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

[1mAUTHOR[0m: Darryl Stoflet (@dstoflet), Simon Kelly (@snopoke)

[1mEXAMPLES:[0m
- name: Manage the state of program httpd to be in started state
  community.general.monit:
    name: httpd
    state: started

