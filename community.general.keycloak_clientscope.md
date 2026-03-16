> MODULE [1mcommunity.general.keycloak_clientscope[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_clientscope.py)

  This module allows you to add, remove or modify Keycloak
  client_scopes using the Keycloak REST API. It requires access to the
  REST API using OpenID Connect; the user connecting and the client
  being used must have the requisite access rights. In a default
  Keycloak installation, admin-cli and an admin user would work, as
  would a separate client definition with the scope tailored to your
  needs and a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/8.0/rest-api/index.html.
  Attributes are multi-valued in the Keycloak API. All attributes are
  lists of individual values and will be returned that way by this
  module. You may pass single values for attributes when calling the
  module, and this will be translated into a list suitable for the
  API.
  When updating a client_scope, where possible provide the
  client_scope ID to the module. This removes a lookup to the API to
  translate the name into the client_scope ID.

[1mOPTIONS[0m (red indicates it is required):

   attributes  A dict of key/value pairs to set as custom attributes
               for the client_scope.
               Values may be single values (for example a string) or a
               list of strings.
        default: null
        type: dict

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

   description  Description for this client_scope.
                This parameter is not required for updating or
                deleting a client_scope.
        default: null
        type: str

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   id      The unique identifier for this client_scope.
           This parameter is not required for updating or deleting a
           client_scope but providing it will reduce the number of API
           calls required.
        default: null
        type: str

   name    Name of the client_scope.
           This parameter is required only when creating or updating
           the client_scope.
        default: null
        type: str

   protocol  Type of client.
             The `docker-v2' value was added in community.general
             8.6.0.
        choices: [openid-connect, saml, wsfed, docker-v2]
        default: null
        type: str

   protocol_mappers  A list of dicts defining protocol mappers for
                     this client.
                     This is `protocolMappers' in the Keycloak REST
                     API.
        aliases: [protocolMappers]
        default: null
        elements: dict
        type: list
        suboptions:

           config  Dict specifying the configuration options for the
                   protocol mapper; the contents differ depending on
                   the value of `protocol_mappers[].protocolMapper'
                   and are not documented other than by the source of
                   the mappers and its parent class(es). An example is
                   given below. It is easiest to obtain valid config
                   values by dumping an already-existing protocol
                   mapper configuration through check-mode in the
                   `existing' return value.
          default: null
          type: dict

           id  Usually a UUID specifying the internal ID of this
               protocol mapper instance.
          default: null
          type: str

           name  The name of this protocol mapper.
          default: null
          type: str

           protocol  This specifies for which protocol this protocol
                     mapper.
                     Is active.
          choices: [openid-connect, saml, wsfed, docker-v2]
          default: null
          type: str

           protocolMapper  The Keycloak-internal name of the type of
                           this protocol-mapper. While an exhaustive
                           list is impossible to provide since this
                           may be extended through SPIs by the user of
                           Keycloak, by default Keycloak as of 3.4
                           ships with at least:
                           `docker-v2-allow-all-mapper'.
                           `oidc-address-mapper'.
                           `oidc-full-name-mapper'.
                           `oidc-group-membership-mapper'.
                           `oidc-hardcoded-claim-mapper'.
                           `oidc-hardcoded-role-mapper'.
                           `oidc-role-name-mapper'.
                           `oidc-script-based-protocol-mapper'.
                           `oidc-sha256-pairwise-sub-mapper'.
                           `oidc-usermodel-attribute-mapper'.
                           `oidc-usermodel-client-role-mapper'.
                           `oidc-usermodel-property-mapper'.
                           `oidc-usermodel-realm-role-mapper'.
                           `oidc-usersessionmodel-note-mapper'.
                           `saml-group-membership-mapper'.
                           `saml-hardcode-attribute-mapper'.
                           `saml-hardcode-role-mapper'.
                           `saml-role-list-mapper'.
                           `saml-role-name-mapper'.
                           `saml-user-attribute-mapper'.
                           `saml-user-property-mapper'.
                           `saml-user-session-note-mapper'.
                           An exhaustive list of available mappers on
                           your installation can be obtained on the
                           admin console by going to Server Info ->
                           Providers and looking under
                           'protocol-mapper'.
          default: null
          type: str

   realm   They Keycloak realm under which this client_scope resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the client_scope.
           On `present', the client_scope will be created if it does
           not yet exist, or updated with the parameters you provide.
           On `absent', the client_scope will be removed if it exists.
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

[1mAUTHOR[0m: Gaëtan Daubresse (@Gaetan2907)

[1mEXAMPLES:[0m
- name: Create a Keycloak client_scopes, authentication with credentials
  community.general.keycloak_clientscope:
    name: my-new-kc-clientscope
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Create a Keycloak client_scopes, authentication with token
  community.general.keycloak_clientscope:
    name: my-new-kc-clientscope
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    token: TOKEN
  delegate_to: localhost

- name: Delete a keycloak client_scopes
  community.general.keycloak_clientscope:
    id: '9d59aa76-2755-48c6-b1af-beb70a82c3cd'
    state: absent
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Delete a Keycloak client_scope based on name
  community.general.keycloak_clientscope:
    name: my-clientscope-for-deletion
    state: absent
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Update the name of a Keycloak client_scope
  community.general.keycloak_clientscope:
    id: '9d59aa76-2755-48c6-b1af-beb70a82c3cd'
    name: an-updated-kc-clientscope-name
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Create a Keycloak client_scope with some custom attributes
  community.general.keycloak_clientscope:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    name: my-new_clientscope
    description: description-of-clientscope
    protocol: openid-connect
    protocol_mappers:
      - config:
          access.token.claim: true
          claim.name: "family_name"
          id.token.claim: true
          jsonType.label: String
          user.attribute: lastName
          userinfo.token.claim: true
        name: family name
        protocol: openid-connect
        protocolMapper: oidc-usermodel-property-mapper
      - config:
          attribute.name: Role
          attribute.nameformat: Basic
          single: false
        name: role list
        protocol: saml
        protocolMapper: saml-role-list-mapper
    attributes:
      attrib1: value1
      attrib2: value2
      attrib3:
        - with
        - numerous
        - individual
        - list
        - items
  delegate_to: localhost

[1mRETURN VALUES:[0m

   end_state  Representation of client scope after module execution
              (sample is truncated).
        returned: on success
        sample:
          adminUrl: http://www.example.com/admin_url
          attributes:
            request.object.signature.alg: RS256
        type: dict

   existing  Representation of existing client scope (sample is
             truncated).
        returned: always
        sample:
          adminUrl: http://www.example.com/admin_url
          attributes:
            request.object.signature.alg: RS256
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: Client_scope testclientscope has been updated
        type: str

   proposed  Representation of proposed client scope.
        returned: always
        sample:
          clientId: test
        type: dict

