> MODULE [1mcommunity.general.simpleinit_msb[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/simpleinit_msb.py)

  Controls services on remote hosts using `simpleinit-msb'.

[1mOPTIONS[0m (red indicates it is required):

   enabled  Whether the service should start on boot.
            At least one of `state' and `enabled' are required.
        default: null
        type: bool

   [1mname[0m    Name of the service.
        aliases: [service]
        type: str

   state   `started'/`stopped' are idempotent actions that do not run
           commands unless necessary. `restarted' always bounces the
           service. `reloaded' always reloads.
           At least one of `state' and `enabled' are required.
           Note that `reloaded' starts the service if it is not
           already started, even if your chosen init system would not
           normally.
        choices: [running, started, stopped, restarted, reloaded]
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
      * This module needs ansible-core 2.15.5 or newer. Older
        versions have a broken and insufficient daemonize
        functionality.

[1mAUTHOR[0m: Vlad Glagolev (@vaygr)

[1mEXAMPLES:[0m
- name: Example action to start service httpd, if not running
  community.general.simpleinit_msb:
    name: httpd
    state: started

- name: Example action to stop service httpd, if running
  community.general.simpleinit_msb:
    name: httpd
    state: stopped

- name: Example action to restart service httpd, in all cases
  community.general.simpleinit_msb:
    name: httpd
    state: restarted

- name: Example action to reload service httpd, in all cases
  community.general.simpleinit_msb:
    name: httpd
    state: reloaded

- name: Example action to enable service httpd, and not touch the running state
  community.general.simpleinit_msb:
    name: httpd
    enabled: true

