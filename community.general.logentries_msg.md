> MODULE [1mcommunity.general.logentries_msg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/logentries_msg.py)

  Send a message to logentries.

[1mOPTIONS[0m (red indicates it is required):

   api     API endpoint.
        default: data.logentries.com
        type: str

   [1mmsg[0m     The message body.
        type: str

   port    API endpoint port.
        default: 80
        type: int

   [1mtoken[0m   Log token.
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

[1mAUTHOR[0m: Jimmy Tang (@jcftang) <jimmy_tang@rapid7.com>

[1mEXAMPLES:[0m
- name: Send a message to logentries
  community.general.logentries_msg:
    token: 00000000-0000-0000-0000-000000000000
    msg: "{{ ansible_hostname }}"

