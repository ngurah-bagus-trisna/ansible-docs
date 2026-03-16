> MODULE [1mcommunity.general.pritunl_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pritunl_user.py)

  A module to manage Pritunl users using the Pritunl API.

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

   state   If `present', the module adds user `user_name' to the
           Pritunl `organization'. If `absent', removes the user
           `user_name' from the Pritunl `organization'.
        choices: [present, absent]
        default: present
        type: str

   user_disabled  Enable/Disable the user `user_name'.
        default: null
        type: bool

   user_email  Email address associated with the user `user_name'.
        default: null
        type: str

   user_gravatar  Enable/Disable Gravatar usage for the user
                  `user_name'.
        default: null
        type: bool

   user_groups  List of groups associated with the user `user_name'.
        default: null
        elements: str
        type: list

   user_mac_addresses  Allowed MAC addresses for the user `user_name'.
        default: null
        elements: str
        type: list

   [1muser_name[0m  Name of the user to create or delete from Pritunl.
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
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Florian Dambrine (@Lowess)

[1mEXAMPLES:[0m
- name: Create the user Foo with email address foo@bar.com in MyOrg
  community.general.pritunl_user:
    state: present
    organization: MyOrg
    user_name: Foo
    user_email: foo@bar.com
    user_mac_addresses:
      - "00:00:00:00:00:99"

- name: Disable the user Foo but keep it in Pritunl
  community.general.pritunl_user:
    state: present
    organization: MyOrg
    user_name: Foo
    user_email: foo@bar.com
    user_disabled: true

- name: Make sure the user Foo is not part of MyOrg anymore
  community.general.pritunl_user:
    state: absent
    organization: MyOrg
    user_name: Foo

[1mRETURN VALUES:[0m

   response  JSON representation of Pritunl Users.
        returned: success
        sample:
          audit: false
          auth_type: google
          bypass_secondary: false
          client_to_client: false
          disabled: false
          dns_mapping: null
          dns_servers: null
          dns_suffix: null
          email: foo@bar.com
          gravatar: true
          groups:
          - foo
          - bar
          id: 5d070dafe63q3b2e6s472c3b
          name: foo@acme.com
          network_links: []
          organization: 58070daee6sf342e6e4s2c36
          organization_name: Acme
          otp_auth: true
          otp_secret: 35H5EJA3XB2$4CWG
          pin: false
          port_forwarding: []
          servers: []
        type: dict

