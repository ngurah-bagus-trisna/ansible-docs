> MODULE [1mcommunity.general.keycloak_authentication_required_actions[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_authentication_required_actions.py)

  This module can register, update and delete required actions.
  It also filters out any duplicate required actions by their alias.
  The first occurrence is preserved.

[1mOPTIONS[0m (red indicates it is required):

   auth_client_id  OpenID Connect `client_id' to authenticate to the
                   API with.
        default: admin-cli
        type: str

   auth_client_secret  Client Secret to use in conjunction with
                       `auth_client_id' (if required).
        default: null
        type: str

   [1mauth_keycloak_url[0m  URL to the Keycloak instance.
        aliases: [url]
        type: str

   auth_password  Password to authenticate for API access with.
        aliases: [password]
        default: null
        type: str

   auth_realm  Keycloak realm name to authenticate to for API access.
        default: null
        type: str

   auth_username  Username to authenticate for API access with.
        aliases: [username]
        default: null
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   [1mrealm[0m   The name of the realm in which are the authentication
           required actions.
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   required_actions  Authentication required action.
        default: null
        elements: dict
        type: list
        suboptions:

           [1malias[0m  Unique name of the required action.
          type: str

           config  Configuration for the required action.
          default: null
          type: dict

           defaultAction  Indicates, if any new user will have the
                          required action assigned to it.
          default: null
          type: bool

           enabled  Indicates, if the required action is enabled or
                    not.
          default: null
          type: bool

           name  Displayed name of the required action. Required for
                 registration.
          default: null
          type: str

           priority  Priority of the required action.
          default: null
          type: int

           providerId  Provider ID of the required action. Required
                       for registration.
          default: null
          type: str

   [1mstate[0m   Control if the realm authentication required actions are
           going to be registered/updated (`present') or deleted
           (`absent').
        choices: [absent, present]
        type: str

   token   Authentication token for Keycloak API.
        default: null
        type: str

   validate_certs  Verify TLS certificates (do not disable this in
                   production).
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

        [4maction_group:[0m
        description: Use `group/community.general.keycloak' in `module_defaults' to set
          defaults for this module.
        membership:
        - community.general.keycloak
        support: full
        version_added: 10.2.0
        version_added_collection: community.general

[1mAUTHOR[0m: Skrekulko (@Skrekulko)

[1mEXAMPLES:[0m
- name: Register a new required action.
  community.general.keycloak_authentication_required_actions:
    auth_client_id: "admin-cli"
    auth_keycloak_url: "http://localhost:8080"
    auth_password: "password"
    auth_realm: "master"
    auth_username: "admin"
    realm: "master"
    required_action:
      - alias: "TERMS_AND_CONDITIONS"
        name: "Terms and conditions"
        providerId: "TERMS_AND_CONDITIONS"
        enabled: true
    state: "present"

- name: Update the newly registered required action.
  community.general.keycloak_authentication_required_actions:
    auth_client_id: "admin-cli"
    auth_keycloak_url: "http://localhost:8080"
    auth_password: "password"
    auth_realm: "master"
    auth_username: "admin"
    realm: "master"
    required_action:
      - alias: "TERMS_AND_CONDITIONS"
        enabled: false
    state: "present"

- name: Delete the updated registered required action.
  community.general.keycloak_authentication_required_actions:
    auth_client_id: "admin-cli"
    auth_keycloak_url: "http://localhost:8080"
    auth_password: "password"
    auth_realm: "master"
    auth_username: "admin"
    realm: "master"
    required_action:
      - alias: "TERMS_AND_CONDITIONS"
    state: "absent"

[1mRETURN VALUES:[0m

   end_state  Representation of the authentication required actions
              after module execution.
        returned: on success
        type: complex
        contains:

           alias  Unique name of the required action.
          sample: test-provider-id
          type: str

           config  Configuration for the required action.
          sample: {}
          type: dict

           defaultAction  Indicates, if any new user will have the
                          required action assigned to it.
          sample: false
          type: bool

           enabled  Indicates, if the required action is enabled or
                    not.
          sample: false
          type: bool

           name  Displayed name of the required action. Required for
                 registration.
          sample: Test provider ID
          type: str

           priority  Priority of the required action.
          sample: 90
          type: int

           providerId  Provider ID of the required action. Required
                       for registration.
          sample: test-provider-id
          type: str

   msg     Message as to what action was taken.
        returned: always
        type: str

