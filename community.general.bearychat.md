> MODULE [1mcommunity.general.bearychat[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bearychat.py)

  The community.general.bearychat module sends notifications to
  https://bearychat.com using the Incoming Robot integration.

[1mOPTIONS[0m (red indicates it is required):

   attachments  Define a list of attachments. For more information,
                see
                https://github.com/bearyinnovative/bearychat-tutorial/blob/master/robots/incoming.md#attachments.
        default: null
        elements: dict
        type: list

   channel  Channel to send the message to. If absent, the message
            goes to the default channel selected by the `url'.
        default: null
        type: str

   markdown  If `true', text will be parsed as markdown.
        default: true
        type: bool

   text    Message to send.
        default: null
        type: str

   [1murl[0m     BearyChat WebHook URL. This authenticates you to the
           bearychat service. It looks like
           `https://hook.bearychat.com/=ae2CF/incoming/e61bd5c57b164e04b11ac02e66f47f60'.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Jiangge Zhang (@tonyseek)

[1mEXAMPLES:[0m
- name: Send notification message via BearyChat
  local_action:
    module: bearychat
    url: |
      https://hook.bearychat.com/=ae2CF/incoming/e61bd5c57b164e04b11ac02e66f47f60
    text: "{{ inventory_hostname }} completed"

- name: Send notification message via BearyChat all options
  local_action:
    module: bearychat
    url: |
      https://hook.bearychat.com/=ae2CF/incoming/e61bd5c57b164e04b11ac02e66f47f60
    text: "{{ inventory_hostname }} completed"
    markdown: false
    channel: "#ansible"
    attachments:
      - title: "Ansible on {{ inventory_hostname }}"
        text: "May the Force be with you."
        color: "#ffffff"
        images:
          - http://example.com/index.png

[1mRETURN VALUES:[0m

   msg     Execution result.
        returned: success
        sample: OK
        type: str

