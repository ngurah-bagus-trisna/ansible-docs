> MODULE [1mcommunity.general.slack[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/slack.py)

  The community.general.slack module sends notifications to
  http://slack.com using the Incoming WebHook integration.

[1mOPTIONS[0m (red indicates it is required):

   attachments  Define a list of attachments. This list mirrors the
                Slack JSON API.
                For more information, see
                https://api.slack.com/docs/attachments.
        default: null
        elements: dict
        type: list

   blocks  Define a list of blocks. This list mirrors the Slack JSON
           API.
           For more information, see https://api.slack.com/block-kit.
        default: null
        elements: dict
        type: list

   channel  Channel to send the message to. If absent, the message
            goes to the channel selected for the `token'.
        default: null
        type: str

   color   Allow text to use default colors - use the default of
           `normal' to not send a custom color bar at the start of the
           message.
           Allowed values for color can be one of `normal', `good',
           `warning', `danger', any valid 3 digit or 6 digit hex color
           value.
        default: normal
        type: str

   domain  Slack (sub)domain for your environment without protocol.
           (For example `example.slack.com'.) In Ansible 1.8 and
           beyond, this is deprecated and may be ignored. See token
           documentation for information.
        default: null
        type: str

   icon_emoji  Emoji for the message sender. See Slack documentation
               for options.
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

   message_id  Optional. Message ID to edit, instead of posting a new
               message.
               If supplied `channel' must be in form of `C0xxxxxxx'.
               use `{{ slack_response.channel }}' to get `channel'
               from previous task run.
               The token needs history scope to get information on the
               message to edit
               (`channels:history,groups:history,mpim:history,im:history').
               Corresponds to `ts' in the Slack API
               (https://api.slack.com/messaging/modifying).
        default: null
        type: str

   msg     Message to send. Note that the module does not handle
           escaping characters. Plain-text angle brackets and
           ampersands should be converted to HTML entities (for
           example `&' to `&amp;') before sending. See Slack's
           documentation
           (https://api.slack.com/docs/message-formatting) for more.
        default: null
        type: str

   parse   Setting for the message parser at Slack.
        choices: [full, none]
        default: null
        type: str

   prepend_hash  Setting for automatically prepending a `#' symbol on
                 the passed in `channel'.
                 The `auto' method prepends a `#' unless `channel'
                 starts with one of `#', `@', `C0', `GF', `G0', `CP'.
                 These prefixes only cover a small set of the prefixes
                 that should not have a `#' prepended. Since an exact
                 condition which `channel' values must not have the
                 `#' prefix is not known, the value `auto' for this
                 option will be deprecated in the future. It is best
                 to explicitly set `prepend_hash=always' or
                 `prepend_hash=never' to obtain the needed behavior.
                 The [1mcurrent default[0m is `auto', which has been
                 [1mdeprecated[0m since community.general 10.2.0. It
                 will change to `never' in community.general 12.0.0.
                 To prevent deprecation warnings you can explicitly
                 set `prepend_hash' to the value you want. We suggest
                 to only use `always' or `never', but not `auto', when
                 explicitly setting a value.
        choices: [always, never, auto]
        default: null
        type: str

   thread_id  Optional. Timestamp of parent message to thread this
              message, see
              https://api.slack.com/docs/message-threading.
        default: null
        type: str

   [1mtoken[0m   Slack integration token. This authenticates you to the
           slack service. Make sure to use the correct type of token,
           depending on what method you use.
           Webhook token: Prior to Ansible 1.8, a token looked like
           `3Ffe373sfhRE6y42Fg3rvf4GlK'. In Ansible 1.8 and above,
           Ansible adapts to the new slack API where tokens look like
           `G922VJP24/D921DW937/3Ffe373sfhRE6y42Fg3rvf4GlK'. If tokens
           are in the new format then slack will ignore any value of
           domain. If the token is in the old format the domain is
           required. Ansible has no control of when slack will get rid
           of the old API. When slack does that the old format will
           stop working. ** Please keep in mind the tokens are not the
           API tokens but are the webhook tokens. In slack these are
           found in the webhook URL which are obtained under the apps
           and integrations. The incoming webhooks can be added in
           that area. In some cases this may be locked by your Slack
           admin and you must request access. It is there that the
           incoming webhooks can be added. The key is on the end of
           the URL given to you in that section.
           WebAPI token: Slack WebAPI requires a personal, bot or work
           application token. These tokens start with `xoxp-', `xoxb-'
           or `xoxa-', for example `xoxb-1234-56789abcdefghijklmnop'.
           WebAPI token is required if you intend to receive
           thread_id. See Slack's documentation
           (https://api.slack.com/docs/token-types) for more
           information.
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
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Ramon de la Fuente (@ramondelafuente)

[1mEXAMPLES:[0m
- name: Send notification message via Slack
  community.general.slack:
    token: thetoken/generatedby/slack
    msg: '{{ inventory_hostname }} completed'
  delegate_to: localhost

- name: Send notification message via Slack all options
  community.general.slack:
    token: thetoken/generatedby/slack
    msg: '{{ inventory_hostname }} completed'
    channel: '#ansible'
    thread_id: '1539917263.000100'
    username: 'Ansible on {{ inventory_hostname }}'
    icon_url: http://www.example.com/some-image-file.png
    link_names: 0
    parse: 'none'
  delegate_to: localhost

- name: Insert a color bar in front of the message for visibility purposes and use the default webhook icon and name configured
    in Slack
  community.general.slack:
    token: thetoken/generatedby/slack
    msg: '{{ inventory_hostname }} is alive!'
    color: good
    username: ''
    icon_url: ''

- name: Insert a color bar in front of the message with valid hex color value
  community.general.slack:
    token: thetoken/generatedby/slack
    msg: 'This message uses color in hex value'
    color: '#00aacc'
    username: ''
    icon_url: ''

- name: Use the attachments API
  community.general.slack:
    token: thetoken/generatedby/slack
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

- name: Use the blocks API
  community.general.slack:
    token: thetoken/generatedby/slack
    blocks:
      - type: section
        text:
          type: mrkdwn
          text: |-
            *System load*
            Display my system load on host A and B
      - type: context
        elements:
          - type: mrkdwn
            text: |-
              *System A*
              load average: 0,74, 0,66, 0,63
          - type: mrkdwn
            text: |-
              *System B*
              load average: 5,16, 4,64, 2,43

- name: Send a message with a link using Slack markup
  community.general.slack:
    token: thetoken/generatedby/slack
    msg: We sent this message using <https://www.ansible.com|Ansible>!

- name: Send a message with angle brackets and ampersands
  community.general.slack:
    token: thetoken/generatedby/slack
    msg: This message has &lt;brackets&gt; &amp; ampersands in plain text.

- name: Initial Threaded Slack message
  community.general.slack:
    channel: '#ansible'
    token: xoxb-1234-56789abcdefghijklmnop
    msg: 'Starting a thread with my initial post.'
  register: slack_response
- name: Add more info to thread
  community.general.slack:
    channel: '#ansible'
    token: xoxb-1234-56789abcdefghijklmnop
    thread_id: "{{ slack_response['ts'] }}"
    color: good
    msg: 'And this is my threaded response!'

- name: Send a message to be edited later on
  community.general.slack:
    token: thetoken/generatedby/slack
    channel: '#ansible'
    msg: Deploying something...
  register: slack_response
- name: Edit message
  community.general.slack:
    token: thetoken/generatedby/slack
    # The 'channel' option does not accept the channel name. It must use the 'channel_id',
    # which can be retrieved for example from 'slack_response' from the previous task.
    channel: "{{ slack_response.channel }}"
    msg: Deployment complete!
    message_id: "{{ slack_response.ts }}"

