> MODULE [1mcommunity.general.pushover[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pushover.py)

  Send notifications through pushover to subscriber list of devices
  and email addresses. Requires pushover app on devices.

[1mOPTIONS[0m (red indicates it is required):

   [1mapp_token[0m  Pushover issued token identifying your pushover app.
        type: str

   device  A device the message should be sent to. Multiple devices
           can be specified, separated by a comma.
        default: null
        type: str

   [1mmsg[0m     What message you wish to send.
        type: str

   pri     Message priority (see https://pushover.net for details).
        choices: ['-2', '-1', '0', '1', '2']
        default: '0'
        type: str

   title   Message title.
        default: null
        type: str

   [1muser_key[0m  Pushover issued authentication key for your user.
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

[1mNOTES:[0m
      * You will require a pushover.net account to use this
        module. But no account is required to receive messages.

[1mAUTHOR[0m: Jim Richardson (@weaselkeeper), Bernd Arnold (@wopfel)

[1mEXAMPLES:[0m
- name: Send notifications via pushover.net
  community.general.pushover:
    msg: '{{ inventory_hostname }} is acting strange ...'
    app_token: wxfdksl
    user_key: baa5fe97f2c5ab3ca8f0bb59
  delegate_to: localhost

- name: Send notifications via pushover.net
  community.general.pushover:
    title: 'Alert!'
    msg: '{{ inventory_hostname }} has exploded in flames, It is now time to panic'
    pri: 1
    app_token: wxfdksl
    user_key: baa5fe97f2c5ab3ca8f0bb59
  delegate_to: localhost

- name: Send notifications via pushover.net to a specific device
  community.general.pushover:
    msg: '{{ inventory_hostname }} has been lost somewhere'
    app_token: wxfdksl
    user_key: baa5fe97f2c5ab3ca8f0bb59
    device: admins-iPhone
  delegate_to: localhost

