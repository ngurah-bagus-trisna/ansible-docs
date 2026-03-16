> MODULE [1mcommunity.general.keycloak_authz_permission[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_authz_permission.py)

  This module allows the administration of Keycloak client
  authorization permissions using the Keycloak REST API. Authorization
  permissions are only available if a client has Authorization
  enabled.
  There are some peculiarities in JSON paths and payloads for
  authorization permissions. In particular POST and PUT operations are
  targeted at permission endpoints, whereas GET requests go to
  policies endpoint. To make matters more interesting the JSON
  responses from GET requests return data in a different format than
  what is expected for POST and PUT. The end result is that it is not
  possible to detect changes to things like policies, scopes or
  resources - at least not without a large number of additional API
  calls. Therefore this module always updates authorization
  permissions instead of attempting to determine if changes are truly
  needed.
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

   decision_strategy  The decision strategy to use with this
                      permission.
        choices: [UNANIMOUS, AFFIRMATIVE, CONSENSUS]
        default: UNANIMOUS
        type: str

   description  The description of the authorization permission.
        default: null
        type: str

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   [1mname[0m    Name of the authorization permission to create.
        type: str

   [1mpermission_type[0m  The type of authorization permission.
                    On `scope' create a scope-based permission.
                    On `resource' create a resource-based permission.
        choices: [resource, scope]
        type: str

   policies  Policy names to attach to this permission.
        default: []
        elements: str
        type: list

   [1mrealm[0m   The name of the Keycloak realm the Keycloak client is in.
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   resources  Resource names to attach to this permission.
              Scope-based permissions can only include one resource.
              Resource-based permissions can include multiple
              resources.
        default: []
        elements: str
        type: list

   scopes  Scope names to attach to this permission.
           Resource-based permissions cannot have scopes attached to
           them.
        default: []
        elements: str
        type: list

   state   State of the authorization permission.
           On `present', the authorization permission will be created
           (or updated if it exists already).
           On `absent', the authorization permission will be removed
           if it exists.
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
        support: none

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
- name: Manage scope-based Keycloak authorization permission
  community.general.keycloak_authz_permission:
    name: ScopePermission
    state: present
    description: Scope permission
    permission_type: scope
    scopes:
      - file:delete
    policies:
      - Default Policy
    client_id: myclient
    realm: myrealm
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: keycloak
    auth_password: keycloak
    auth_realm: master

- name: Manage resource-based Keycloak authorization permission
  community.general.keycloak_authz_permission:
    name: ResourcePermission
    state: present
    description: Resource permission
    permission_type: resource
    resources:
      - Default Resource
    policies:
      - Default Policy
    client_id: myclient
    realm: myrealm
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: keycloak
    auth_password: keycloak
    auth_realm: master

[1mRETURN VALUES:[0m

   end_state  Representation of the authorization permission after
              module execution.
        returned: on success
        type: complex
        contains:

           decisionStrategy  The decision strategy to use.
          returned: when `state=present'
          sample: UNANIMOUS
          type: str

           description  Description of the authorization permission.
          returned: when `state=present'
          sample: Resource Permission
          type: str

           id  ID of the authorization permission.
          returned: when `state=present'
          sample: 9da05cd2-b273-4354-bbd8-0c133918a454
          type: str

           logic  The logic used for the permission (part of the
                  payload, but has a fixed value).
          returned: when `state=present'
          sample: POSITIVE
          type: str

           name  Name of the authorization permission.
          returned: when `state=present'
          sample: ResourcePermission
          type: str

           policies  IDs of policies attached to this permission.
          returned: when `state=present'
          sample: [9da05cd2-b273-4354-bbd8-0c133918a454]
          type: list

           resources  IDs of resources attached to this permission.
          returned: when `state=present'
          sample: [49e052ff-100d-4b79-a9dd-52669ed3c11d]
          type: list

           scopes  IDs of scopes attached to this permission.
          returned: when `state=present'
          sample: [9da05cd2-b273-4354-bbd8-0c133918a454]
          type: list

           type  Type of the authorization permission.
          returned: when `state=present'
          sample: resource
          type: str

   msg     Message as to what action was taken.
        returned: always
        type: str

