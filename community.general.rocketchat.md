> MODULE [1mcommunity.general.rocketchat[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rocketchat.py)

  This module sends notifications to Rocket Chat through the Incoming
  WebHook integration.

[1mOPTIONS[0m (red indicates it is required):

   attachments  Define a list of attachments.
        default: null
        elements: dict
        type: list

   channel  Channel to send the message to. If absent, the message
            goes to the channel selected for the `token' specified
            during the creation of webhook.
        default: null
        type: str

   color   Allow text to use default colors - use the default of
           `normal' to not send a custom color bar at the start of the
           message.
        choices: [normal, good, warning, danger]
        default: normal
        type: str

   [1mdomain[0m  The domain for your environment without protocol. (For
           example `example.com' or `chat.example.com').
        type: str

   icon_emoji  Emoji for the message sender. The representation for
               the available emojis can be got from Rocket Chat.
               For example `:thumbsup:'.
               If `icon_emoji' is set, `icon_url' will not be used.
        default: null
        type: str

   icon_url  URL for the message sender's icon.
        default: https://docs.ansible.com/favicon.ico
        type: str

   link_names  Automatically create links for channels and usernames
               in `msg'.
        choices: [1, 0]
        default: 1
        type: int

   msg     Message to be sent.
        default: null
        type: str

   protocol  Specify the protocol used to send notification messages
             before the webhook URL (that is, `http' or `https').
        choices: [http, https]
        default: https
        type: str

   [1mtoken[0m   Rocket Chat Incoming Webhook integration token. This
           provides authentication to Rocket Chat's Incoming webhook
           for posting messages.
        type: str

   username  This is the sender of the message.
        default: Ansible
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
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Ramon de la Fuente (@ramondelafuente)

[1mEXAMPLES:[0m
- name: Send notification message through Rocket Chat
  community.general.rocketchat:
    token: thetoken/generatedby/rocketchat
    domain: chat.example.com
    msg: '{{ inventory_hostname }} completed'
  delegate_to: localhost

- name: Send notification message through Rocket Chat all options
  community.general.rocketchat:
    domain: chat.example.com
    token: thetoken/generatedby/rocketchat
    msg: '{{ inventory_hostname }} completed'
    channel: #ansible
    username: 'Ansible on {{ inventory_hostname }}'
    icon_url: http://www.example.com/some-image-file.png
    link_names: 0
  delegate_to: localhost

- name: Insert a color bar in front of the message for visibility purposes and use the default webhook icon and name configured
    in rocketchat
  community.general.rocketchat:
    token: thetoken/generatedby/rocketchat
    domain: chat.example.com
    msg: '{{ inventory_hostname }} is alive!'
    color: good
    username: ''
    icon_url: ''
  delegate_to: localhost

- name: Use the attachments API
  community.general.rocketchat:
    token: thetoken/generatedby/rocketchat
    domain: chat.example.com
    attachments:
      - text: Display my system load on host A and B
        color: #ff00dd
        title: System load
        fields:
          - title: System A
            value: 'load average: 0,74, 0,66, 0,63'
            short: true
          - title: System B
            value: 'load average: 5,16, 4,64, 2,43'
            short: true
  delegate_to: localhost

[1mRETURN VALUES:[0m

   changed  A flag indicating if any change was made or not.
        returned: success
        sample: false
        type: bool

