> MODULE [1mcommunity.general.jabber[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jabber.py)

  Send a message to jabber.

[1mOPTIONS[0m (red indicates it is required):

   encoding  Message encoding.
        default: null
        type: str

   host    Host to connect, overrides user info.
        default: null
        type: str

   [1mmsg[0m     The message body.
        type: str

   [1mpassword[0m  Password for user to connect.
        type: str

   port    Port to connect to, overrides default.
        default: 5222
        type: int

   [1mto[0m      User ID or name of the room, when using room use a slash to
           indicate your nick.
        type: str

   [1muser[0m    User as which to connect.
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

[1mREQUIREMENTS:[0m  python xmpp (xmpppy)


[1mAUTHOR[0m: Brian Coca (@bcoca)

[1mEXAMPLES:[0m
- name: Send a message to a user
  community.general.jabber:
    user: mybot@example.net
    password: secret
    to: friend@example.net
    msg: Ansible task finished

- name: Send a message to a room
  community.general.jabber:
    user: mybot@example.net
    password: secret
    to: mychaps@conference.example.net/ansiblebot
    msg: Ansible task finished

- name: Send a message, specifying the host and port
  community.general.jabber:
    user: mybot@example.net
    host: talk.example.net
    port: 5223
    password: secret
    to: mychaps@example.net
    msg: Ansible task finished

