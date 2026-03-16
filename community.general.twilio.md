> MODULE [1mcommunity.general.twilio[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/twilio.py)

  Sends a text message to a phone number through the Twilio messaging
  API.

[1mOPTIONS[0m (red indicates it is required):

   [1maccount_sid[0m  User's Twilio account token found on the account page.
        type: str

   [1mauth_token[0m  User's Twilio authentication token.
        type: str

   [1mfrom_number[0m  The Twilio number to send the text message from,
                format `+15551112222'.
        type: str

   media_url  A URL with a picture, video or sound clip to send with
              an MMS (multimedia message) instead of a plain SMS.
        default: null
        type: str

   [1mmsg[0m     The body of the text message.
        type: str

   [1mto_numbers[0m  One or more phone numbers to send the text message to,
               format `+15551112222'.
        aliases: [to_number]
        elements: str
        type: list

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
      * This module is non-idempotent because it sends an email
        through the external API. It is idempotent only in the
        case that the module fails.
      * Like the other notification modules, this one requires
        an external dependency to work. In this case, you need a
        Twilio account with a purchased or verified phone number
        to send the text message.

[1mAUTHOR[0m: Matt Makai (@makaimc)

[1mEXAMPLES:[0m
# send an SMS about the build status to (555) 303 5681
# note: replace account_sid and auth_token values with your credentials
# and you have to have the 'from_number' on your Twilio account
- name: Send a text message to a mobile phone through Twilio
  community.general.twilio:
    msg: All servers with webserver role are now configured.
    account_sid: ACXXXXXXXXXXXXXXXXX
    auth_token: ACXXXXXXXXXXXXXXXXX
    from_number: "+15552014545"
    to_number: "+15553035681"
  delegate_to: localhost

# send an SMS to multiple phone numbers about the deployment
# note: replace account_sid and auth_token values with your credentials
# and you have to have the 'from_number' on your Twilio account
- name: Send a text message to a mobile phone through Twilio
  community.general.twilio:
    msg: This server configuration is now complete.
    account_sid: ACXXXXXXXXXXXXXXXXX
    auth_token: ACXXXXXXXXXXXXXXXXX
    from_number: "+15553258899"
    to_numbers:
      - "+15551113232"
      - "+12025551235"
      - "+19735559010"
  delegate_to: localhost

# send an MMS to a single recipient with an update on the deployment
# and an image of the results
# note: replace account_sid and auth_token values with your credentials
# and you have to have the 'from_number' on your Twilio account
- name: Send a text message to a mobile phone through Twilio
  community.general.twilio:
    msg: Deployment complete!
    account_sid: ACXXXXXXXXXXXXXXXXX
    auth_token: ACXXXXXXXXXXXXXXXXX
    from_number: "+15552014545"
    to_number: "+15553035681"
    media_url: https://demo.twilio.com/logo.png
  delegate_to: localhost

