> MODULE [1mcommunity.general.telegram[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/telegram.py)

  Send notifications using telegram bot, to a verified group or user.
  Also, the user may try to use any other telegram bot API method, if
  you specify `api_method' argument.

[1mOPTIONS[0m (red indicates it is required):

   api_args  Any parameters for the method.
             For reference to default method, `SendMessage', see
             https://core.telegram.org/bots/api#sendmessage.
        default: null
        type: dict

   api_method  Bot API method.
               For reference, see https://core.telegram.org/bots/api.
        default: SendMessage
        type: str

   [1mtoken[0m   Token identifying your telegram bot.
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
      * You will require a telegram account and create telegram
        bot to use this module.

[1mAUTHOR[0m: Artem Feofanov (@tyouxa), Nikolai Lomov (@lomserman)

[1mEXAMPLES:[0m
- name: Send notify to Telegram
  community.general.telegram:
    token: '9999999:XXXXXXXXXXXXXXXXXXXXXXX'
    api_args:
      chat_id: 000000
      parse_mode: "markdown"
      text: "Your precious application has been deployed: https://example.com"
      disable_web_page_preview: true
      disable_notification: true

- name: Forward message to someone
  community.general.telegram:
    token: '9999999:XXXXXXXXXXXXXXXXXXXXXXX'
    api_method: forwardMessage
    api_args:
      chat_id: 000000
      from_chat_id: 111111
      disable_notification: true
      message_id: '{{ saved_msg_id }}'

[1mRETURN VALUES:[0m

   msg     The message you attempted to send.
        returned: success
        sample: Ansible task finished
        type: str

   telegram_error  Error message gotten from Telegram API.
        returned: failure
        sample: 'Bad Request: message text is empty'
        type: str

