> MODULE [1mcommunity.general.pushbullet[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pushbullet.py)

  This module sends push notifications through Pushbullet to channels
  or devices.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  Push bullet API token.
        type: str

   body    Body of the notification, for example details of the fault
           you are alerting.
        default: null
        type: str

   channel  The channel TAG you wish to broadcast a push notification,
            as seen on the "My Channels" > "Edit your channel" at
            Pushbullet page.
        default: null
        type: str

   device  The device NAME you wish to send a push notification, as
           seen on the Pushbullet main page.
        default: null
        type: str

   push_type  Thing you wish to push.
        choices: [note, link]
        default: note
        type: str

   [1mtitle[0m   Title of the notification.
        type: str

   url     URL field, used when `push_type=link'.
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
      * Requires `pushbullet.py' Python package on the remote
        host. You can install it through `pip' with `pip install
        pushbullet.py'.
      * See https://github.com/randomchars/pushbullet.py.

[1mREQUIREMENTS:[0m  pushbullet.py


[1mAUTHOR[0m: Willy Barro (@willybarro)

[1mEXAMPLES:[0m
- name: Sends a push notification to a device
  community.general.pushbullet:
    api_key: "ABC123abc123ABC123abc123ABC123ab"
    device: "Chrome"
    title: "You may see this on Google Chrome"

- name: Sends a link to a device
  community.general.pushbullet:
    api_key: ABC123abc123ABC123abc123ABC123ab
    device: Chrome
    push_type: link
    title: Ansible Documentation
    body: https://docs.ansible.com/

- name: Sends a push notification to a channel
  community.general.pushbullet:
    api_key: ABC123abc123ABC123abc123ABC123ab
    channel: my-awesome-channel
    title: Broadcasting a message to the #my-awesome-channel folks

- name: Sends a push notification with title and body to a channel
  community.general.pushbullet:
    api_key: ABC123abc123ABC123abc123ABC123ab
    channel: my-awesome-channel
    title: ALERT! Signup service is down
    body: Error rate on signup service is over 90% for more than 2 minutes

