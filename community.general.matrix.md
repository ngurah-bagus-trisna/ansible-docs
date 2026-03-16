> MODULE [1mcommunity.general.matrix[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/matrix.py)

  This module sends html formatted notifications to matrix rooms.

[1mOPTIONS[0m (red indicates it is required):

   [1mhs_url[0m  URL of the homeserver, where the CS-API is reachable.
        type: str

   [1mmsg_html[0m  HTML form of the message to send to matrix.
        type: str

   [1mmsg_plain[0m  Plain text form of the message to send to matrix,
              usually markdown.
        type: str

   password  The password to log in with.
        default: null
        type: str

   [1mroom_id[0m  ID of the room to send the notification to.
        type: str

   token   Authentication token for the API call. If provided,
           `user_id' and `password' are not required.
        default: null
        type: str

   user_id  The user ID of the user.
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

[1mREQUIREMENTS:[0m  matrix-client (Python library)


[1mAUTHOR[0m: Jan Christian Grünhage (@jcgruenhage)

[1mEXAMPLES:[0m
- name: Send matrix notification with token
  community.general.matrix:
    msg_plain: "**hello world**"
    msg_html: "<b>hello world</b>"
    room_id: "!12345678:server.tld"
    hs_url: "https://matrix.org"
    token: "{{ matrix_auth_token }}"

- name: Send matrix notification with user_id and password
  community.general.matrix:
    msg_plain: "**hello world**"
    msg_html: "<b>hello world</b>"
    room_id: "!12345678:server.tld"
    hs_url: "https://matrix.org"
    user_id: "ansible_notification_bot"
    password: "{{ matrix_auth_password }}"

