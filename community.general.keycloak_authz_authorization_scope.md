> MODULE [1mcommunity.general.keycloak_authz_authorization_scope[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_authz_authorization_scope.py)

  This module allows the administration of Keycloak client
  Authorization Scopes using the Keycloak REST API. Authorization
  Scopes are only available if a client has Authorization enabled.
  This module requires access to the REST API using OpenID Connect;
  the user connecting and the realm being used must have the requisite
  access rights. In a default Keycloak installation, admin-cli and an
  admin user would work, as would a separate realm definition with the
  scope tailored to your needs and a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase options used by Keycloak. The Authorization Services paths
  and payloads have not officially been documented by the Keycloak
  project.
  https://www.puppeteers.net/blog/keycloak-authorization-services-rest-api-paths-and-payload/.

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

   [1mclient_id[0m  The `clientId' of the Keycloak client that should have
              the authorization scope.
              This is usually a human-readable name of the Keycloak
              client.
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   display_name  The display name of the authorization scope.
        default: null
        type: str

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   icon_uri  The icon URI for the authorization scope.
        default: null
        type: str

   [1mname[0m    Name of the authorization scope to create.
        type: str

   [1mrealm[0m   The name of the Keycloak realm the Keycloak client is in.
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the authorization scope.
           On `present', the authorization scope will be created (or
           updated if it exists already).
           On `absent', the authorization scope will be removed if it
           exists.
        choices: [present, absent]
        default: present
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

[1mAUTHOR[0m: Samuli Seppänen (@mattock)

[1mEXAMPLES:[0m
- name: Manage Keycloak file:delete authorization scope
  keycloak_authz_authorization_scope:
    name: file:delete
    state: present
    display_name: File delete
    client_id: myclient
    realm: myrealm
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: keycloak
    auth_password: keycloak
    auth_realm: master

[1mRETURN VALUES:[0m

   end_state  Representation of the authorization scope after module
              execution.
        returned: on success
        type: complex
        contains:

           display_name  Display name of the authorization scope.
          returned: when `state=present'
          sample: File delete
          type: str

           icon_uri  Icon URI for the authorization scope.
          returned: when `state=present'
          sample: http://localhost/icon.png
          type: str

           id  ID of the authorization scope.
          returned: when `state=present'
          sample: a6ab1cf2-1001-40ec-9f39-48f23b6a0a41
          type: str

           name  Name of the authorization scope.
          returned: when `state=present'
          sample: file:delete
          type: str

   msg     Message as to what action was taken.
        returned: always
        type: str

