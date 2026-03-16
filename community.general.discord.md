> MODULE [1mcommunity.general.discord[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/discord.py)

  Sends a message to a Discord channel using the Discord webhook API.

[1mOPTIONS[0m (red indicates it is required):

   avatar_url  Overrides the default avatar of the webhook.
        default: null
        type: str

   content  Content of the message to the Discord channel.
            At least one of `content' and `embeds' must be specified.
        default: null
        type: str

   embeds  Send messages as Embeds to the Discord channel.
           Embeds can have a colored border, embedded images, text
           fields and more.
           Allowed parameters are described in the Discord Docs:
           https://discord.com/developers/docs/resources/channel#embed-object.
           At least one of `content' and `embeds' must be specified.
        default: null
        elements: dict
        type: list

   tts     Set this to `true' if this is a TTS (Text to Speech)
           message.
        default: false
        type: bool

   username  Overrides the default username of the webhook.
        default: null
        type: str

   [1mwebhook_id[0m  The webhook ID.
               Format from Discord webhook URL:
               `/webhooks/{webhook.id}/{webhook.token}'.
        type: str

   [1mwebhook_token[0m  The webhook token.
                  Format from Discord webhook URL:
                  `/webhooks/{webhook.id}/{webhook.token}'.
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

[1mSEE ALSO:[0m
      * API documentation
           Documentation for Discord API.
           https://discord.com/developers/docs/resources/webhook#execute-webhook

[1mAUTHOR[0m: Christian Wollinger (@cwollinger)

[1mEXAMPLES:[0m
- name: Send a message to the Discord channel
  community.general.discord:
    webhook_id: "00000"
    webhook_token: "XXXYYY"
    content: "This is a message from ansible"

- name: Send a message to the Discord channel with specific username and avatar
  community.general.discord:
    webhook_id: "00000"
    webhook_token: "XXXYYY"
    content: "This is a message from ansible"
    username: Ansible
    avatar_url: "https://docs.ansible.com/ansible/latest/_static/images/logo_invert.png"

- name: Send a embedded message to the Discord channel
  community.general.discord:
    webhook_id: "00000"
    webhook_token: "XXXYYY"
    embeds:
      - title: "Embedded message"
        description: "This is an embedded message"
        footer:
          text: "Author: Ansible"
        image:
          url: "https://docs.ansible.com/ansible/latest/_static/images/logo_invert.png"

- name: Send two embedded messages
  community.general.discord:
    webhook_id: "00000"
    webhook_token: "XXXYYY"
    embeds:
      - title: "First message"
        description: "This is my first embedded message"
        footer:
          text: "Author: Ansible"
        image:
          url: "https://docs.ansible.com/ansible/latest/_static/images/logo_invert.png"
      - title: "Second message"
        description: "This is my first second message"
        footer:
          text: "Author: Ansible"
          icon_url: "https://docs.ansible.com/ansible/latest/_static/images/logo_invert.png"
        fields:
          - name: "Field 1"
            value: "Value of my first field"
          - name: "Field 2"
            value: "Value of my second field"
        timestamp: "{{ ansible_date_time.iso8601 }}"

[1mRETURN VALUES:[0m

   http_code  Response Code returned by Discord API.
        returned: always
        sample: 204
        type: int

