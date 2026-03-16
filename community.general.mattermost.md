> MODULE [1mcommunity.general.mattermost[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/mattermost.py)

  Sends notifications to http://your.mattermost.url using the Incoming
  WebHook integration.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_key[0m  Mattermost webhook API key. Log into your Mattermost site,
            go to Menu -> Integration -> Incoming Webhook -> Add
            Incoming Webhook. This will give you full URL. `api_key'
            is the last part.
            http://mattermost.example.com/hooks/API_KEY.
        type: str

   attachments  Define a list of attachments.
                For more information, see
                https://developers.mattermost.com/integrate/admin-guide/admin-message-attachments/.
                Required when `text' is not set.
        default: null
        elements: dict
        type: list

   channel  Channel to send the message to. If absent, the message
            goes to the channel selected for the `api_key'.
        default: null
        type: str

   icon_url  URL for the message sender's icon.
        default: https://docs.ansible.com/favicon.ico
        type: str

   priority  Set a priority for the message.
        choices: [important, urgent]
        default: null
        type: str

   text    Text to send. Note that the module does not handle escaping
           characters.
           Required when `attachments' is not set.
        default: null
        type: str

   [1murl[0m     Mattermost URL (for example
           `http://mattermost.yourcompany.com').
        type: str

   username  This is the sender of the message (Username Override need
             to be enabled by mattermost admin, see mattermost doc).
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
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Benjamin Jolivot (@bjolivot)

[1mEXAMPLES:[0m
- name: Send notification message via Mattermost
  community.general.mattermost:
    url: http://mattermost.example.com
    api_key: my_api_key
    text: '{{ inventory_hostname }} completed'

- name: Send notification message via Mattermost all options
  community.general.mattermost:
    url: http://mattermost.example.com
    api_key: my_api_key
    text: '{{ inventory_hostname }} completed'
    channel: notifications
    username: 'Ansible on {{ inventory_hostname }}'
    icon_url: http://www.example.com/some-image-file.png
    priority: important

- name: Send attachments message via Mattermost
  community.general.mattermost:
    url: http://mattermost.example.com
    api_key: my_api_key
    attachments:
      - text: Display my system load on host A and B
        color: '#ff00dd'
        title: System load
        fields:
          - title: System A
            value: "load average: 0,74, 0,66, 0,63"
            short: true
          - title: System B
            value: 'load average: 5,16, 4,64, 2,43'
            short: true

[1mRETURN VALUES:[0m

   payload  Mattermost payload.
        returned: success
        type: str

   webhook_url  URL the webhook is sent to.
        returned: success
        type: str

