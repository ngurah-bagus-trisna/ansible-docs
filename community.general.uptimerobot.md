> MODULE [1mcommunity.general.uptimerobot[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/uptimerobot.py)

  This module lets you start and pause Uptime Robot Monitoring.

[1mOPTIONS[0m (red indicates it is required):

   [1mapikey[0m  Uptime Robot API key.
        type: str

   [1mmonitorid[0m  ID of the monitor to check.
        type: str

   [1mstate[0m   Define whether or not the monitor should be running or
           paused.
        choices: [started, paused]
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
      * Support for adding and removing monitors and alert
        contacts has not yet been implemented.

[1mREQUIREMENTS:[0m  Valid Uptime Robot API Key


[1mAUTHOR[0m: Nate Kingsley (@nate-kingsley)

[1mEXAMPLES:[0m
- name: Pause the monitor with an ID of 12345
  community.general.uptimerobot:
    monitorid: 12345
    apikey: 12345-1234512345
    state: paused

- name: Start the monitor with an ID of 12345
  community.general.uptimerobot:
    monitorid: 12345
    apikey: 12345-1234512345
    state: started

