> MODULE [1mcommunity.general.pingdom[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pingdom.py)

  This module will let you pause/unpause Pingdom alerts.

[1mOPTIONS[0m (red indicates it is required):

   [1mcheckid[0m  Pingdom ID of the check.
        type: str

   [1mkey[0m     Pingdom API key.
        type: str

   [1mpasswd[0m  Pingdom user password.
        type: str

   [1mstate[0m   Define whether or not the check should be running or
           paused.
        choices: [running, paused, started, stopped]
        type: str

   [1muid[0m     Pingdom user ID.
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

[1mNOTES:[0m
      * This module does not yet have support to add/remove
        checks.

[1mREQUIREMENTS:[0m  This pingdom python library:
        https://github.com/mbabineau/pingdom-python


[1mAUTHOR[0m: Dylan Silva (@thaumos), Justin Johns (!UNKNOWN)

[1mEXAMPLES:[0m
- name: Pause the check with the ID of 12345
  community.general.pingdom:
    uid: example@example.com
    passwd: password123
    key: apipassword123
    checkid: 12345
    state: paused

- name: Unpause the check with the ID of 12345
  community.general.pingdom:
    uid: example@example.com
    passwd: password123
    key: apipassword123
    checkid: 12345
    state: running

