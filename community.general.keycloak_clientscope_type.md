> MODULE [1mcommunity.general.keycloak_clientscope_type[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_clientscope_type.py)

  This module allows you to set the type (optional, default) of
  clientscopes using the Keycloak REST API. It requires access to the
  REST API using OpenID Connect; the user connecting and the client
  being used must have the requisite access rights. In a default
  Keycloak installation, admin-cli and an admin user would work, as
  would a separate client definition with the scope tailored to your
  needs and a user having the expected roles.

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

   client_id  The `client_id' of the client. If not set the
              clientscope types are set as a default for the realm.
        aliases: [clientId]
        default: null
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   default_clientscopes  Client scopes that should be of type default.
        default: null
        elements: str
        type: list

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   optional_clientscopes  Client scopes that should be of type
                          optional.
        default: null
        elements: str
        type: list

   realm   The Keycloak realm.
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
        support: full

        [4maction_group:[0m
        description: Use `group/community.general.keycloak' in `module_defaults' to set
          defaults for this module.
        membership:
        - community.general.keycloak
        support: full
        version_added: 10.2.0
        version_added_collection: community.general

[1mAUTHOR[0m: Simon Pahl (@simonpahl)

[1mEXAMPLES:[0m
- name: Set default client scopes on realm level
  community.general.keycloak_clientscope_type:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: "MyCustomRealm"
    default_clientscopes: ['profile', 'roles']
  delegate_to: localhost


- name: Set default and optional client scopes on client level with token auth
  community.general.keycloak_clientscope_type:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    token: TOKEN
    realm: "MyCustomRealm"
    client_id: "MyCustomClient"
    default_clientscopes: ['profile', 'roles']
    optional_clientscopes: ['phone']
  delegate_to: localhost

[1mRETURN VALUES:[0m

   end_state  Representation of client scopes after module execution.
              The sample is truncated.
        returned: on success
        sample:
          default_clientscopes:
          - profile
          - role
          optional_clientscopes: []
        type: dict

   existing  Representation of client scopes before module execution.
        returned: always
        sample:
          default_clientscopes:
          - profile
          - role
          optional_clientscopes:
          - phone
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: ''
        type: str

   proposed  Representation of proposed client-scope types mapping.
        returned: always
        sample:
          default_clientscopes:
          - profile
          - role
          optional_clientscopes: []
        type: dict

