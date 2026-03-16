> MODULE [1mcommunity.general.typetalk[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/typetalk.py)

  Send a message to typetalk using typetalk API.

[1mOPTIONS[0m (red indicates it is required):

   [1mclient_id[0m  OAuth2 client ID.
        type: str

   [1mclient_secret[0m  OAuth2 client secret.
        type: str

   [1mmsg[0m     Message body.
        type: str

   [1mtopic[0m   Topic ID to post message.
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  json


[1mAUTHOR[0m: Takashi Someda (@tksmd)

[1mEXAMPLES:[0m
- name: Send a message to typetalk
  community.general.typetalk:
    client_id: 12345
    client_secret: 12345
    topic: 1
    msg: install completed

