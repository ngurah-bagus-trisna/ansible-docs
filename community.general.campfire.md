> MODULE [1mcommunity.general.campfire[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/campfire.py)

  Send a message to Campfire.
  Messages with newlines will result in a "Paste" message being sent.

[1mOPTIONS[0m (red indicates it is required):

   [1mmsg[0m     The message body.
        type: str

   notify  Send a notification sound before the message.
        choices: [56k, bell, bezos, bueller, clowntown, cottoneyejoe, crickets, dadgummit, dangerzone,
          danielsan, deeper, drama, greatjob, greyjoy, guarantee, heygirl, horn, horror, inconceivable,
          live, loggins, makeitso, noooo, nyan, ohmy, ohyeah, pushit, rimshot, rollout, rumble,
          sax, secret, sexyback, story, tada, tmyk, trololo, trombone, unix, vuvuzela, what,
          whoomp, yeah, yodel]
        default: null
        type: str

   [1mroom[0m    Room number to which the message should be sent.
        type: str

   [1msubscription[0m  The subscription name to use.
        type: str

   [1mtoken[0m   API token.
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

[1mAUTHOR[0m: Adam Garside (@fabulops)

[1mEXAMPLES:[0m
- name: Send a message to Campfire
  community.general.campfire:
    subscription: foo
    token: 12345
    room: 123
    msg: Task completed.

- name: Send a message to Campfire
  community.general.campfire:
    subscription: foo
    token: 12345
    room: 123
    notify: loggins
    msg: Task completed ... with feeling.

