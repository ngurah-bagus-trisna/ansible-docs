> MODULE [1mcommunity.general.cisco_webex[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/cisco_webex.py)

  Send a message to a Cisco Webex Teams Room or Individual with
  options to control the formatting.

[1mOPTIONS[0m (red indicates it is required):

   [1mmsg[0m     The message you would like to send.
        type: str

   msg_type  Specifies how you would like the message formatted.
        aliases: [message_type]
        choices: [text, markdown]
        default: text
        type: str

   [1mpersonal_token[0m  Your personal access token required to validate the
                   Webex Teams API.
        aliases: [token]
        type: str

   [1mrecipient_id[0m  The unique identifier associated with the supplied
                 `recipient_type'.
        type: str

   [1mrecipient_type[0m  The request parameter you would like to send the
                   message to.
                   Messages can be sent to either a room or individual
                   (by ID or E-Mail).
        choices: [roomId, toPersonEmail, toPersonId]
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
      * The `recipient_type' must be valid for the supplied
        `recipient_id'.
      * Full API documentation can be found at
        https://developer.webex.com/docs/api/basics.

[1mAUTHOR[0m: Drew Rusell (@drew-russell)

[1mEXAMPLES:[0m
# Note: The following examples assume a variable file has been imported
# that contains the appropriate information.

- name: Cisco Webex Teams - Markdown Message to a Room
  community.general.cisco_webex:
    recipient_type: roomId
    recipient_id: "{{ room_id }}"
    msg_type: markdown
    personal_token: "{{ token }}"
    msg: "**Cisco Webex Teams Ansible Module - Room Message in Markdown**"

- name: Cisco Webex Teams - Text Message to a Room
  community.general.cisco_webex:
    recipient_type: roomId
    recipient_id: "{{ room_id }}"
    msg_type: text
    personal_token: "{{ token }}"
    msg: "Cisco Webex Teams Ansible Module - Room Message in Text"

- name: Cisco Webex Teams - Text Message by an Individuals ID
  community.general.cisco_webex:
    recipient_type: toPersonId
    recipient_id: "{{ person_id}}"
    msg_type: text
    personal_token: "{{ token }}"
    msg: "Cisco Webex Teams Ansible Module - Text Message to Individual by ID"

- name: Cisco Webex Teams - Text Message by an Individuals E-Mail Address
  community.general.cisco_webex:
    recipient_type: toPersonEmail
    recipient_id: "{{ person_email }}"
    msg_type: text
    personal_token: "{{ token }}"
    msg: "Cisco Webex Teams Ansible Module - Text Message to Individual by E-Mail"

[1mRETURN VALUES:[0m

   message  The Response Message returned by the Webex Teams API.
            Full Response Code explanations can be found at
            https://developer.webex.com/docs/api/basics.
        returned: always
        sample: OK (585 bytes)
        type: str

   status_code  The Response Code returned by the Webex Teams API.
                Full Response Code explanations can be found at
                https://developer.webex.com/docs/api/basics.
        returned: always
        sample: 200
        type: int

