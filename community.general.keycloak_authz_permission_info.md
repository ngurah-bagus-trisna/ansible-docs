> MODULE [1mcommunity.general.keycloak_authz_permission_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_authz_permission_info.py)

  This module allows querying information about Keycloak client
  authorization permissions from the resources endpoint using the
  Keycloak REST API. Authorization permissions are only available if a
  client has Authorization enabled.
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

   [1mclient_id[0m  The clientId of the keycloak client that should have the
              authorization scope.
              This is usually a human-readable name of the Keycloak
              client.
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   [1mname[0m    Name of the authorization permission to create.
        type: str

   [1mrealm[0m   The name of the Keycloak realm the Keycloak client is in.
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

        [4maction_group:[0m
        description: Use `group/community.general.keycloak' in `module_defaults' to set
          defaults for this module.
        membership:
        - community.general.keycloak
        support: full
        version_added: 10.2.0
        version_added_collection: community.general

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

[1mAUTHOR[0m: Samuli Seppänen (@mattock)

[1mEXAMPLES:[0m
- name: Query Keycloak authorization permission
  community.general.keycloak_authz_permission_info:
    name: ScopePermission
    client_id: myclient
    realm: myrealm
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: keycloak
    auth_password: keycloak
    auth_realm: master

[1mRETURN VALUES:[0m

   msg     Message as to what action was taken.
        returned: always
        type: str

   queried_state  State of the resource (a policy) as seen by
                  Keycloak.
        returned: on success
        type: complex
        contains:

           config  Configuration of the permission (empty in all
                   observed cases).
          sample: {}
          type: dict

           decisionStrategy  The decision strategy.
          sample: UNANIMOUS
          type: str

           description  Description of the authorization permission.
          sample: Resource Permission
          type: str

           id  ID of the authorization permission.
          sample: 9da05cd2-b273-4354-bbd8-0c133918a454
          type: str

           logic  The logic used for the permission (part of the
                  payload, but has a fixed value).
          sample: POSITIVE
          type: str

           name  Name of the authorization permission.
          sample: ResourcePermission
          type: str

           type  Type of the authorization permission.
          sample: resource
          type: str

