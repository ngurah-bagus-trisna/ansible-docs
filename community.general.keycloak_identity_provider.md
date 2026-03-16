> MODULE [1mcommunity.general.keycloak_identity_provider[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_identity_provider.py)

  This module allows you to add, remove or modify Keycloak identity
  providers using the Keycloak REST API. It requires access to the
  REST API using OpenID Connect; the user connecting and the client
  being used must have the requisite access rights. In a default
  Keycloak installation, admin-cli and an admin user would work, as
  would a separate client definition with the scope tailored to your
  needs and a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/15.0/rest-api/index.html.

[1mOPTIONS[0m (red indicates it is required):

   add_read_token_role_on_create  Enable/disable whether new users can
                                  read any stored tokens. This assigns
                                  the `broker.read-token' role.
        aliases: [addReadTokenRoleOnCreate]
        default: null
        type: bool

   [1malias[0m   The alias uniquely identifies an identity provider and it
           is also used to build the redirect URI.
        type: str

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

   authenticate_by_default  Specifies if this identity provider should
                            be used by default for authentication even
                            before displaying login screen.
        aliases: [authenticateByDefault]
        default: null
        type: bool

   config  Dict specifying the configuration options for the provider;
           the contents differ depending on the value of
           `provider_id'. Examples are given below for `oidc' and
           `saml'. It is easiest to obtain valid config values by
           dumping an already-existing identity provider configuration
           through check-mode in the `existing' field.
        default: null
        type: dict
        suboptions:

           authorizationUrl  The Authorization URL.
          default: null
          type: str

           backchannelSupported  Does the external IDP support
                                 backchannel logout?
          default: null
          type: str

           clientAuthMethod  The client authentication method.
          default: null
          type: str

           clientId  The client or client identifier registered within
                     the identity provider.
          default: null
          type: str

           clientSecret  The client or client secret registered within
                         the identity provider.
          default: null
          type: str

           defaultScope  The scopes to be sent when asking for
                         authorization.
          default: null
          type: str

           entityId  The Entity ID that will be used to uniquely
                     identify this SAML Service Provider.
          default: null
          type: str

           gui_order  Number defining order of the provider in GUI
                      (for example, on Login page).
          aliases: [guiOrder]
          default: null
          type: int

           hide_on_login_page  If hidden, login with this provider is
                               possible only if requested explicitly,
                               for example using the `kc_idp_hint'
                               parameter.
          aliases: [hideOnLoginPage]
          default: null
          type: bool

           issuer  The issuer identifier for the issuer of the
                   response. If not provided, no validation will be
                   performed.
          default: null
          type: str

           jwksUrl  URL where identity provider keys in JWK format are
                    stored. See JWK specification for more details.
          default: null
          type: str

           logoutUrl  End session endpoint to use to logout user from
                      external IDP.
          default: null
          type: str

           nameIDPolicyFormat  Specifies the URI reference
                               corresponding to a name identifier
                               format.
          default: null
          type: str

           principalType  Way to identify and track external users
                          from the assertion.
          default: null
          type: str

           singleLogoutServiceUrl  The URL that must be used to send
                                   logout requests.
          default: null
          type: str

           singleSignOnServiceUrl  The URL that must be used to send
                                   authentication requests (SAML
                                   AuthnRequest).
          default: null
          type: str

           sync_mode  Default sync mode for all mappers. The sync mode
                      determines when user data will be synced using
                      the mappers.
          aliases: [syncMode]
          default: null
          type: str

           tokenUrl  The Token URL.
          default: null
          type: str

           useJwksUrl  If the switch is on, identity provider public
                       keys will be downloaded from given JWKS URL.
          default: null
          type: bool

           userInfoUrl  The User Info URL.
          default: null
          type: str

           validateSignature  Enable/disable signature validation of
                              external IDP signatures.
          default: null
          type: bool

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   display_name  Friendly name for identity provider.
        aliases: [displayName]
        default: null
        type: str

   enabled  Enable/disable this identity provider.
        default: null
        type: bool

   first_broker_login_flow_alias  Alias of authentication flow, which
                                  is triggered after first login with
                                  this identity provider.
        aliases: [firstBrokerLoginFlowAlias]
        default: null
        type: str

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   link_only  If true, users cannot log in through this provider. They
              can only link to this provider. This is useful if you do
              not want to allow login from the provider, but want to
              integrate with a provider.
        aliases: [linkOnly]
        default: null
        type: bool

   mappers  A list of dicts defining mappers associated with this
            Identity Provider.
        default: null
        elements: dict
        type: list
        suboptions:

           config  Dict specifying the configuration options for the
                   mapper; the contents differ depending on the value
                   of `mappers[].identityProviderMapper'.
          default: null
          type: dict

           id  Unique ID of this mapper.
          default: null
          type: str

           identityProviderAlias  Alias of the identity provider for
                                  this mapper.
          default: null
          type: str

           identityProviderMapper  Type of mapper.
          default: null
          type: str

           name  Name of the mapper.
          default: null
          type: str

   post_broker_login_flow_alias  Alias of authentication flow, which
                                 is triggered after each login with
                                 this identity provider.
        aliases: [postBrokerLoginFlowAlias]
        default: null
        type: str

   provider_id  Protocol used by this provider (supported values are
                `oidc' or `saml').
        aliases: [providerId]
        default: null
        type: str

   realm   The Keycloak realm under which this identity provider
           resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the identity provider.
           On `present', the identity provider will be created if it
           does not yet exist, or updated with the parameters you
           provide.
           On `absent', the identity provider will be removed if it
           exists.
        choices: [present, absent]
        default: present
        type: str

   store_token  Enable/disable whether tokens must be stored after
                authenticating users.
        aliases: [storeToken]
        default: null
        type: bool

   token   Authentication token for Keycloak API.
        default: null
        type: str

   trust_email  If enabled, email provided by this provider is not
                verified even if verification is enabled for the
                realm.
        aliases: [trustEmail]
        default: null
        type: bool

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

[1mAUTHOR[0m: Laurent Paumier (@laurpaum)

[1mEXAMPLES:[0m
- name: Create OIDC identity provider, authentication with credentials
  community.general.keycloak_identity_provider:
    state: present
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: admin
    auth_password: admin
    realm: myrealm
    alias: oidc-idp
    display_name: OpenID Connect IdP
    enabled: true
    provider_id: oidc
    config:
      issuer: https://idp.example.com
      authorizationUrl: https://idp.example.com/auth
      tokenUrl: https://idp.example.com/token
      userInfoUrl: https://idp.example.com/userinfo
      clientAuthMethod: client_secret_post
      clientId: my-client
      clientSecret: secret
      syncMode: FORCE
    mappers:
      - name: first_name
        identityProviderMapper: oidc-user-attribute-idp-mapper
        config:
          claim: first_name
          user.attribute: first_name
          syncMode: INHERIT
      - name: last_name
        identityProviderMapper: oidc-user-attribute-idp-mapper
        config:
          claim: last_name
          user.attribute: last_name
          syncMode: INHERIT

- name: Create SAML identity provider, authentication with credentials
  community.general.keycloak_identity_provider:
    state: present
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: admin
    auth_password: admin
    realm: myrealm
    alias: saml-idp
    display_name: SAML IdP
    enabled: true
    provider_id: saml
    config:
      entityId: https://auth.example.com/auth/realms/myrealm
      singleSignOnServiceUrl: https://idp.example.com/login
      wantAuthnRequestsSigned: true
      wantAssertionsSigned: true
    mappers:
      - name: roles
        identityProviderMapper: saml-user-attribute-idp-mapper
        config:
          user.attribute: roles
          attribute.friendly.name: User Roles
          attribute.name: roles
          syncMode: INHERIT

[1mRETURN VALUES:[0m

   end_state  Representation of identity provider after module
              execution.
        returned: on success
        sample:
          addReadTokenRoleOnCreate: false
          alias: my-idp
          authenticateByDefault: false
          config:
            authorizationUrl: https://idp.example.com/auth
            clientAuthMethod: client_secret_post
            clientId: my-client
            clientSecret: '**********'
            issuer: https://idp.example.com
            tokenUrl: https://idp.example.com/token
            userInfoUrl: https://idp.example.com/userinfo
          displayName: OpenID Connect IdP
          enabled: true
          firstBrokerLoginFlowAlias: first broker login
          internalId: 4d28d7e3-1b80-45bb-8a30-5822bf55aa1c
          linkOnly: false
          providerId: oidc
          storeToken: false
          trustEmail: false
        type: dict

   existing  Representation of existing identity provider.
        returned: always
        sample:
          addReadTokenRoleOnCreate: false
          alias: my-idp
          authenticateByDefault: false
          config:
            authorizationUrl: https://old.example.com/auth
            clientAuthMethod: client_secret_post
            clientId: my-client
            clientSecret: '**********'
            issuer: https://old.example.com
            syncMode: FORCE
            tokenUrl: https://old.example.com/token
            userInfoUrl: https://old.example.com/userinfo
          displayName: OpenID Connect IdP
          enabled: true
          firstBrokerLoginFlowAlias: first broker login
          internalId: 4d28d7e3-1b80-45bb-8a30-5822bf55aa1c
          linkOnly: false
          providerId: oidc
          storeToken: false
          trustEmail: false
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: Identity provider my-idp has been created
        type: str

   proposed  Representation of proposed identity provider.
        returned: always
        sample:
          config:
            authorizationUrl: https://idp.example.com/auth
            clientAuthMethod: client_secret_post
            clientId: my-client
            clientSecret: secret
            issuer: https://idp.example.com
            tokenUrl: https://idp.example.com/token
            userInfoUrl: https://idp.example.com/userinfo
          displayName: OpenID Connect IdP
          providerId: oidc
        type: dict

