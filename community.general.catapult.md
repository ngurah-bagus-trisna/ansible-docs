> MODULE [1mcommunity.general.catapult[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/catapult.py)

  Allows notifications to be sent using SMS / MMS using the catapult
  bandwidth API.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_secret[0m  API Secret from API account page.
        type: str

   [1mapi_token[0m  API Token from API account page.
        type: str

   [1mdest[0m    The phone number or numbers the message should be sent to
           (must be in E.164 format, like `+19195551212').
        elements: str
        type: list

   media   For MMS messages, a media URL to the location of the media
           to be sent with the message.
        default: null
        type: str

   [1mmsg[0m     The contents of the text message (must be 2048 characters
           or less).
        type: str

   [1msrc[0m     One of your catapult telephone numbers the message should
           come from (must be in E.164 format, like `+19195551212').
        type: str

   [1muser_id[0m  User ID from API account page.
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
      * Will return changed even if the media URL is wrong.
      * Will return changed if the destination number is
        invalid.

[1mAUTHOR[0m: Jonathan Mainguy (@Jmainguy)

[1mEXAMPLES:[0m
- name: Send a mms to multiple users
  community.general.catapult:
    src: "+15035555555"
    dest:
      - "+12525089000"
      - "+12018994225"
    media: "http://example.com/foobar.jpg"
    msg: "Task is complete"
    user_id: "{{ user_id }}"
    api_token: "{{ api_token }}"
    api_secret: "{{ api_secret }}"

- name: Send a sms to a single user
  community.general.catapult:
    src: "+15035555555"
    dest: "+12018994225"
    msg: "Consider yourself notified"
    user_id: "{{ user_id }}"
    api_token: "{{ api_token }}"
    api_secret: "{{ api_secret }}"

[1mRETURN VALUES:[0m

   changed  Whether the API accepted the message.
        returned: always
        sample: true
        type: bool

