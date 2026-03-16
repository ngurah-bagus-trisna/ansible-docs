> MODULE [1mcommunity.general.hipchat[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hipchat.py)

  Send a message to a Hipchat room, with options to control the
  formatting.
[1mDEPRECATED: [0m
	Reason: The hipchat service has been discontinued and the self-hosted variant has been End of Life since 2020.
	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   api     API URL if using a self-hosted hipchat server. For Hipchat
           API version 2 use the default URI with `/v2' instead of
           `/v1'.
        default: https://api.hipchat.com/v1
        type: str

   color   Background color for the message.
        choices: [yellow, red, green, purple, gray, random]
        default: yellow
        type: str

   [1mmsg[0m     The message body.
        type: str

   msg_format  Message format.
        choices: [text, html]
        default: text
        type: str

   msg_from  Name the message will appear to be sent from. Max length
             is 15 characters - above this it will be truncated.
        aliases: [from]
        default: Ansible
        type: str

   notify  If true, a notification will be triggered for users in the
           room.
        default: true
        type: bool

   [1mroom[0m    ID or name of the room.
        type: str

   [1mtoken[0m   API token.
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Shirou Wakayama (@shirou), Paul Bourdel (@pb8226)

[1mEXAMPLES:[0m
- name: Send a message to a Hipchat room
  community.general.hipchat:
    room: notif
    msg: Ansible task finished

- name: Send a message to a Hipchat room using Hipchat API version 2
  community.general.hipchat:
    api: https://api.hipchat.com/v2/
    token: OAUTH2_TOKEN
    room: notify
    msg: Ansible task finished

