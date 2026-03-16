> MODULE [1mcommunity.general.keycloak_clientsecret_regenerate[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_clientsecret_regenerate.py)

  This module allows you to regenerate a Keycloak client secret using
  the Keycloak REST API. It requires access to the REST API using
  OpenID Connect; the user connecting and the client being used must
  have the requisite access rights. In a default Keycloak
  installation, admin-cli and an admin user would work, as would a
  separate client definition with the scope tailored to your needs and
  a user having the expected roles.
  When regenerating a client secret, where possible provide the
  client's ID (not client_id) to the module. This removes a lookup to
  the API to translate the client_id into the client ID.
  Note that this module returns the client secret. To avoid this
  showing up in the logs, please add `no_log: true' to the task.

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

   client_id  The client_id of the client. Passing this instead of ID
              results in an extra API call.
        aliases: [clientId]
        default: null
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   id      The unique identifier for this client.
           This parameter is not required for getting or generating a
           client secret but providing it will reduce the number of
           API calls required.
        default: null
        type: str

   realm   They Keycloak realm under which this client resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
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
        support: none

        [4maction_group:[0m
        description: Use `group/community.general.keycloak' in `module_defaults' to set
          defaults for this module.
        membership:
        - community.general.keycloak
        support: full
        version_added: 10.2.0
        version_added_collection: community.general

[1mAUTHOR[0m: Fynn Chen (@fynncfchen), John Cant (@johncant)

[1mEXAMPLES:[0m
- name: Regenerate a Keycloak client secret, authentication with credentials
  community.general.keycloak_clientsecret_regenerate:
    id: '9d59aa76-2755-48c6-b1af-beb70a82c3cd'
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost
  no_log: true

- name: Regenerate a Keycloak client secret, authentication with token
  community.general.keycloak_clientsecret_regenerate:
    id: '9d59aa76-2755-48c6-b1af-beb70a82c3cd'
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    token: TOKEN
  delegate_to: localhost
  no_log: true

- name: Regenerate a Keycloak client secret, passing client_id instead of id
  community.general.keycloak_clientsecret_info:
    client_id: 'myClientId'
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    token: TOKEN
  delegate_to: localhost
  no_log: true

[1mRETURN VALUES:[0m

   end_state  Representation of the client credential after module
              execution.
        returned: on success
        type: complex
        contains:

           type  Credential type.
          returned: always
          sample: secret
          type: str

           value  Client secret.
          returned: always
          sample: cUGnX1EIeTtPPAkcyGMv0ncyqDPu68P1
          type: str

   msg     Message as to what action was taken.
        returned: always
        type: str

