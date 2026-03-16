> MODULE [1mcommunity.general.grove[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/grove.py)

  The `grove' module sends a message for a service to a Grove.io
  channel.

[1mOPTIONS[0m (red indicates it is required):

   [1mchannel_token[0m  Token of the channel to post to.
        type: str

   icon_url  Icon for the service.
        default: null
        type: str

   [1mmessage_content[0m  Message content.
                    The alias `message' has been removed in
                    community.general 4.0.0.
        type: str

   service  Name of the service (displayed as the "user" in the
            message).
        default: ansible
        type: str

   url     Service URL for the web client.
        default: null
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
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Jonas Pfenniger (@zimbatm)

[1mEXAMPLES:[0m
- name: Sends a notification to a grove.io channel
  community.general.grove:
    channel_token: 6Ph62VBBJOccmtTPZbubiPzdrhipZXtg
    service: my-app
    message: 'deployed {{ target }}'

