> MODULE [1mcommunity.general.logentries[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/logentries.py)

  Sends logs to LogEntries in realtime.

[1mOPTIONS[0m (red indicates it is required):

   logtype  Type of the log.
        aliases: [type]
        default: null
        type: str

   name    Name of the log.
        default: null
        type: str

   [1mpath[0m    Path to a log file.
        type: str

   state   Following state of the log.
        choices: [present, absent, followed, unfollowed]
        default: present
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
      * Requires the LogEntries agent which can be installed
        following the instructions at logentries.com.

[1mAUTHOR[0m: Ivan Vanderbyl (@ivanvanderbyl)

[1mEXAMPLES:[0m
- name: Track nginx logs
  community.general.logentries:
    path: /var/log/nginx/access.log
    state: present
    name: nginx-access-log

- name: Stop tracking nginx logs
  community.general.logentries:
    path: /var/log/nginx/error.log
    state: absent

