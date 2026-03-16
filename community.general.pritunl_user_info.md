> MODULE [1mcommunity.general.pritunl_user_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pritunl_user_info.py)

  A module to list Pritunl users using the Pritunl API.

[1mOPTIONS[0m (red indicates it is required):

   [1morganization[0m  The name of the organization the user is part of.
        aliases: [org]
        type: str

   [1mpritunl_api_secret[0m  API Secret found in Administrators > USERNAME >
                       API Secret.
        type: str

   [1mpritunl_api_token[0m  API Token of a Pritunl admin user.
                      It needs to be enabled in Administrators >
                      USERNAME > Enable Token Authentication.
        type: str

   [1mpritunl_url[0m  URL and port of the Pritunl server on which the API is
                enabled.
        type: str

   user_name  Name of the user to filter on Pritunl.
        default: null
        type: str

   user_type  Type of the user `user_name'.
        choices: [client, server]
        default: client
        type: str

   validate_certs  If certificates should be validated or not.
                   This should never be set to `false', except if you
                   are very sure that your connection to the server
                   can not be subject to a Man In The Middle attack.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Florian Dambrine (@Lowess)

[1mEXAMPLES:[0m
- name: List all existing users part of the organization MyOrg
  community.general.pritunl_user_info:
    state: list
    organization: MyOrg

- name: Search for the user named Florian part of the organization MyOrg
  community.general.pritunl_user_info:
    state: list
    organization: MyOrg
    user_name: Florian

[1mRETURN VALUES:[0m

   users   List of Pritunl users.
        elements: dict
        returned: success
        sample: [{audit: false, auth_type: google, bypass_secondary: false, client_to_client: false,
            disabled: false, dns_mapping: null, dns_servers: null, dns_suffix: null, email: foo@bar.com,
            gravatar: true, groups: [foo, bar], id: 5d070dafe63q3b2e6s472c3b, name: foo@acme.com,
            network_links: [], organization: 58070daee6sf342e6e4s2c36, organization_name: Acme,
            otp_auth: true, otp_secret: 35H5EJA3XB2$4CWG, pin: false, port_forwarding: [],
            servers: []}]
        type: list

