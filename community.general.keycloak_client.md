> MODULE [1mcommunity.general.keycloak_client[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_client.py)

  This module allows the administration of Keycloak clients using the
  Keycloak REST API. It requires access to the REST API using OpenID
  Connect; the user connecting and the client being used must have the
  requisite access rights. In a default Keycloak installation,
  admin-cli and an admin user would work, as would a separate client
  definition with the scope tailored to your needs and a user having
  the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/8.0/rest-api/index.html. Aliases
  are provided so camelCased versions can be used as well.
  The Keycloak API does not always sanity check inputs, for example
  you can set SAML-specific settings on an OpenID Connect client for
  instance and the other way around. Be careful. If you do not specify
  a setting, usually a sensible default is chosen.

[1mOPTIONS[0m (red indicates it is required):

   admin_url  URL to the admin interface of the client. This is
              `adminUrl' in the Keycloak REST API.
        aliases: [adminUrl]
        default: null
        type: str

   always_display_in_console  Whether or not to display this client in
                              account console, even if the user does
                              not have an active session.
        aliases: [alwaysDisplayInConsole]
        default: null
        type: bool

   attributes  A dict of further attributes for this client. This can
               contain various configuration settings; an example is
               given in the examples section. While an exhaustive list
               of permissible options is not available; possible
               options as of Keycloak 3.4 are listed below. The
               Keycloak API does not validate whether a given option
               is appropriate for the protocol used; if specified
               anyway, Keycloak will simply not use it.
        default: null
        type: dict
        suboptions:

           jwks.url  For OpenID-Connect clients, URL where client keys
                     in JWK are stored.
          default: null

           jwt.credential.certificate  For OpenID-Connect clients,
                                       client certificate for
                                       validating JWT issued by client
                                       and signed by its key,
                                       base64-encoded.
          default: null

           request.object.signature.alg  For OpenID-Connect clients,
                                         JWA algorithm which the
                                         client needs to use when
                                         sending OIDC request object.
                                         One of `any', `none',
                                         `RS256'.
          default: null

           saml.authnstatement  For SAML clients, boolean specifying
                                whether or not a statement containing
                                method and timestamp should be
                                included in the login response.
          default: null

           saml.client.signature  For SAML clients, boolean specifying
                                  whether a client signature is
                                  required and validated.
          default: null

           saml.encrypt  Boolean specifying whether SAML assertions
                         should be encrypted with the client's public
                         key.
          default: null

           saml.force.post.binding  For SAML clients, boolean
                                    specifying whether always to use
                                    POST binding for responses.
          default: null

           saml.onetimeuse.condition  For SAML clients, boolean
                                      specifying whether a OneTimeUse
                                      condition should be included in
                                      login responses.
          default: null

           saml.server.signature  Boolean specifying whether SAML
                                  documents should be signed by the
                                  realm.
          default: null

           saml.server.signature.keyinfo.ext  For SAML clients,
                                              boolean specifying
                                              whether REDIRECT signing
                                              key lookup should be
                                              optimized through
                                              inclusion of the signing
                                              key ID in the SAML
                                              Extensions element.
          default: null

           saml.signature.algorithm  Signature algorithm used to sign
                                     SAML documents. One of
                                     `RSA_SHA256', `RSA_SHA1',
                                     `RSA_SHA512', or `DSA_SHA1'.
          default: null

           saml.signing.certificate  SAML signing key certificate,
                                     base64-encoded.
          default: null

           saml.signing.private.key  SAML signing key private key,
                                     base64-encoded.
          default: null

           saml_assertion_consumer_url_post  SAML POST Binding URL for
                                             the client's assertion
                                             consumer service (login
                                             responses).
          default: null

           saml_assertion_consumer_url_redirect  SAML Redirect Binding
                                                 URL for the client's
                                                 assertion consumer
                                                 service (login
                                                 responses).
          default: null

           saml_force_name_id_format  For SAML clients, Boolean
                                      specifying whether to ignore
                                      requested NameID subject format
                                      and using the configured one
                                      instead.
          default: null

           saml_name_id_format  For SAML clients, the NameID format to
                                use (one of `username', `email',
                                `transient', or `persistent').
          default: null

           saml_signature_canonicalization_method  SAML signature
                                                   canonicalization
                                                   method. This is one
                                                   of four values,
                                                   namely
                                                   `http://www.w3.org/2001/10/xml-exc-c14n#'
                                                   for EXCLUSIVE,
                                                   `http://www.w3.org/2001/10/xml-exc-c14n#WithComments'
                                                   for
                                                   EXCLUSIVE_WITH_COMMENTS,
                                                   `http://www.w3.org/TR/2001/REC-xml-c14n-20010315'
                                                   for INCLUSIVE, and
                                                   `http://www.w3.org/TR/2001/REC-xml-c14n-20010315#WithComments'
                                                   for
                                                   INCLUSIVE_WITH_COMMENTS.
          default: null

           saml_single_logout_service_url_post  SAML POST binding URL
                                                for the client's
                                                single logout service.
          default: null

           saml_single_logout_service_url_redirect  SAML redirect
                                                    binding URL for
                                                    the client's
                                                    single logout
                                                    service.
          default: null

           use.jwks.url  For OpenID-Connect clients, boolean
                         specifying whether to use a JWKS URL to
                         obtain client public keys.
          default: null

           user.info.response.signature.alg  For OpenID-Connect
                                             clients, JWA algorithm
                                             for signed
                                             UserInfo-endpoint
                                             responses. One of `RS256'
                                             or `unsigned'.
          default: null

           x509.allow.regex.pattern.comparison  For OpenID-Connect
                                                clients, boolean
                                                specifying whether to
                                                allow `x509.subjectdn'
                                                as regular expression.
          default: null
          type: bool
          added in: version 9.5.0 of community.general

           x509.subjectdn  For OpenID-Connect clients, subject which
                           will be used to authenticate the client.
          default: null
          type: str
          added in: version 9.5.0 of community.general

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

   authentication_flow_binding_overrides  Override realm
                                          authentication flow
                                          bindings.
        aliases: [authenticationFlowBindingOverrides]
        default: null
        type: dict
        suboptions:

           browser  Flow ID of the browser authentication flow.
                    `authentication_flow_binding_overrides.browser'
                    and
                    `authentication_flow_binding_overrides.browser_name'
                    are mutually exclusive.
          default: null
          type: str

           browser_name  Flow name of the browser authentication flow.
                         `authentication_flow_binding_overrides.browser'
                         and
                         `authentication_flow_binding_overrides.browser_name'
                         are mutually exclusive.
          aliases: [browserName]
          default: null
          type: str
          added in: version 9.1.0 of community.general

           direct_grant  Flow ID of the direct grant authentication
                         flow.
                         `authentication_flow_binding_overrides.direct_grant'
                         and
                         `authentication_flow_binding_overrides.direct_grant_name'
                         are mutually exclusive.
          aliases: [directGrant]
          default: null
          type: str

           direct_grant_name  Flow name of the direct grant
                              authentication flow.
                              `authentication_flow_binding_overrides.direct_grant'
                              and
                              `authentication_flow_binding_overrides.direct_grant_name'
                              are mutually exclusive.
          aliases: [directGrantName]
          default: null
          type: str
          added in: version 9.1.0 of community.general

   authorization_services_enabled  Are authorization services enabled
                                   for this client or not (OpenID
                                   connect). This is
                                   `authorizationServicesEnabled' in
                                   the Keycloak REST API.
        aliases: [authorizationServicesEnabled]
        default: null
        type: bool

   authorization_settings  A data structure defining the authorization
                           settings for this client. For reference,
                           please see the Keycloak API docs at
                           https://www.keycloak.org/docs-api/8.0/rest-api/index.html#_resourceserverrepresentation.
                           This is `authorizationSettings' in the
                           Keycloak REST API.
        aliases: [authorizationSettings]
        default: null
        type: dict

   base_url  Default URL to use when the auth server needs to redirect
             or link back to the client This is `baseUrl' in the
             Keycloak REST API.
        aliases: [baseUrl]
        default: null
        type: str

   bearer_only  The access type of this client is bearer-only. This is
                `bearerOnly' in the Keycloak REST API.
        aliases: [bearerOnly]
        default: null
        type: bool

   client_authenticator_type  How do clients authenticate with the
                              auth server? Either `client-secret',
                              `client-jwt', or `client-x509' can be
                              chosen. When using `client-secret', the
                              module parameter `secret' can set it,
                              for `client-jwt', you can use the keys
                              `use.jwks.url', `jwks.url', and
                              `jwt.credential.certificate' in the
                              `attributes' module parameter to
                              configure its behavior. For
                              `client-x509' you can use the keys
                              `x509.allow.regex.pattern.comparison'
                              and `x509.subjectdn' in the `attributes'
                              module parameter to configure which
                              certificate(s) to accept.
                              This is `clientAuthenticatorType' in the
                              Keycloak REST API.
        aliases: [clientAuthenticatorType]
        choices: [client-secret, client-jwt, client-x509]
        default: null
        type: str

   client_id  Client ID of client to be worked on. This is usually an
              alphanumeric name chosen by you. Either this or `id' is
              required. If you specify both, `id' takes precedence.
              This is `clientId' in the Keycloak REST API.
        aliases: [clientId]
        default: null
        type: str

   client_template  Client template to use for this client. If it does
                    not exist this field will silently be dropped.
                    This is `clientTemplate' in the Keycloak REST API.
        aliases: [clientTemplate]
        default: null
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   consent_required  If enabled, users have to consent to client
                     access. This is `consentRequired' in the Keycloak
                     REST API.
        aliases: [consentRequired]
        default: null
        type: bool

   default_client_scopes  List of default client scopes.
        aliases: [defaultClientScopes]
        default: null
        elements: str
        type: list

   default_roles  List of default roles for this client. If the client
                  roles referenced do not exist yet, they will be
                  created. This is `defaultRoles' in the Keycloak REST
                  API.
        aliases: [defaultRoles]
        default: null
        elements: str
        type: list

   description  Description of the client in Keycloak.
        default: null
        type: str

   direct_access_grants_enabled  Are direct access grants enabled for
                                 this client or not (OpenID connect).
                                 This is `directAccessGrantsEnabled'
                                 in the Keycloak REST API.
        aliases: [directAccessGrantsEnabled]
        default: null
        type: bool

   enabled  Is this client enabled or not?
        default: null
        type: bool

   frontchannel_logout  Is frontchannel logout enabled for this client
                        or not. This is `frontchannelLogout' in the
                        Keycloak REST API.
        aliases: [frontchannelLogout]
        default: null
        type: bool

   full_scope_allowed  Is the "Full Scope Allowed" feature set for
                       this client or not. This is `fullScopeAllowed'
                       in the Keycloak REST API.
        aliases: [fullScopeAllowed]
        default: null
        type: bool

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   id      ID of client to be worked on. This is usually an UUID.
           Either this or `client_id' is required. If you specify
           both, this takes precedence.
        default: null
        type: str

   implicit_flow_enabled  Enable implicit flow for this client or not
                          (OpenID connect). This is
                          `implicitFlowEnabled' in the Keycloak REST
                          API.
        aliases: [implicitFlowEnabled]
        default: null
        type: bool

   name    Name of the client (this is not the same as `client_id').
        default: null
        type: str

   node_re_registration_timeout  Cluster node re-registration timeout
                                 for this client. This is
                                 `nodeReRegistrationTimeout' in the
                                 Keycloak REST API.
        aliases: [nodeReRegistrationTimeout]
        default: null
        type: int

   not_before  Revoke any tokens issued before this date for this
               client (this is a UNIX timestamp). This is `notBefore'
               in the Keycloak REST API.
        aliases: [notBefore]
        default: null
        type: int

   optional_client_scopes  List of optional client scopes.
        aliases: [optionalClientScopes]
        default: null
        elements: str
        type: list

   protocol  Type of client.
             At creation only, default value will be `openid-connect'
             if `protocol' is omitted.
             The `docker-v2' value was added in community.general
             8.6.0.
        choices: [openid-connect, saml, docker-v2]
        default: null
        type: str

   protocol_mappers  A list of dicts defining protocol mappers for
                     this client. This is `protocolMappers' in the
                     Keycloak REST API.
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
                   `existing' field.
          default: null
          type: dict

           consentRequired  Specifies whether a user needs to provide
                            consent to a client for this mapper to be
                            active.
          default: null
          type: bool

           consentText  The human-readable name of the consent the
                        user is presented to accept.
          default: null
          type: str

           id  Usually a UUID specifying the internal ID of this
               protocol mapper instance.
          default: null
          type: str

           name  The name of this protocol mapper.
          default: null
          type: str

           protocol  This specifies for which protocol this protocol
                     mapper is active.
          choices: [openid-connect, saml, docker-v2]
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

   public_client  Is the access type for this client public or not.
                  This is `publicClient' in the Keycloak REST API.
        aliases: [publicClient]
        default: null
        type: bool

   realm   The realm to create the client in.
        default: master
        type: str

   redirect_uris  Acceptable redirect URIs for this client. This is
                  `redirectUris' in the Keycloak REST API.
        aliases: [redirectUris]
        default: null
        elements: str
        type: list

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   registered_nodes  Dict of registered cluster nodes (with `nodename'
                     as the key and last registration time as the
                     value). This is `registeredNodes' in the Keycloak
                     REST API.
        aliases: [registeredNodes]
        default: null
        type: dict

   registration_access_token  The registration access token provides
                              access for clients to the client
                              registration service. This is
                              `registrationAccessToken' in the
                              Keycloak REST API.
        aliases: [registrationAccessToken]
        default: null
        type: str

   root_url  Root URL appended to relative URLs for this client. This
             is `rootUrl' in the Keycloak REST API.
        aliases: [rootUrl]
        default: null
        type: str

   secret  When using `client_authenticator_type=client-secret' (the
           default), you can specify a secret here (otherwise one will
           be generated if it does not exit). If changing this secret,
           the module will not register a change currently (but the
           changed secret will be saved).
        default: null
        type: str

   service_accounts_enabled  Are service accounts enabled for this
                             client or not (OpenID connect). This is
                             `serviceAccountsEnabled' in the Keycloak
                             REST API.
        aliases: [serviceAccountsEnabled]
        default: null
        type: bool

   standard_flow_enabled  Enable standard flow for this client or not
                          (OpenID connect). This is
                          `standardFlowEnabled' in the Keycloak REST
                          API.
        aliases: [standardFlowEnabled]
        default: null
        type: bool

   state   State of the client.
           On `present', the client will be created (or updated if it
           exists already).
           On `absent', the client will be removed if it exists.
        choices: [present, absent]
        default: present
        type: str

   surrogate_auth_required  Whether or not surrogate auth is required.
                            This is `surrogateAuthRequired' in the
                            Keycloak REST API.
        aliases: [surrogateAuthRequired]
        default: null
        type: bool

   token   Authentication token for Keycloak API.
        default: null
        type: str

   use_template_config  Whether or not to use configuration from the
                        `client_template'. This is `useTemplateConfig'
                        in the Keycloak REST API.
        aliases: [useTemplateConfig]
        default: null
        type: bool

   use_template_mappers  Whether or not to use mapper configuration
                         from the `client_template'. This is
                         `useTemplateMappers' in the Keycloak REST
                         API.
        aliases: [useTemplateMappers]
        default: null
        type: bool

   use_template_scope  Whether or not to use scope configuration from
                       the `client_template'. This is
                       `useTemplateScope' in the Keycloak REST API.
        aliases: [useTemplateScope]
        default: null
        type: bool

   validate_certs  Verify TLS certificates (do not disable this in
                   production).
        default: true
        type: bool

   web_origins  List of allowed CORS origins. This is `webOrigins' in
                the Keycloak REST API.
        aliases: [webOrigins]
        default: null
        elements: str
        type: list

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

[1mAUTHOR[0m: Eike Frost (@eikef)

[1mEXAMPLES:[0m
- name: Create or update Keycloak client (minimal example), authentication with credentials
  community.general.keycloak_client:
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    client_id: test
    state: present
  delegate_to: localhost


- name: Create or update Keycloak client (minimal example), authentication with token
  community.general.keycloak_client:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    token: TOKEN
    client_id: test
    state: present
  delegate_to: localhost


- name: Delete a Keycloak client
  community.general.keycloak_client:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    client_id: test
    state: absent
  delegate_to: localhost


- name: Create or update a Keycloak client (minimal example), with x509 authentication
  community.general.keycloak_client:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: master
    state: present
    client_id: test
    client_authenticator_type: client-x509
    attributes:
      x509.subjectdn: "CN=client"
      x509.allow.regex.pattern.comparison: false


- name: Create or update a Keycloak client (with all the bells and whistles)
  community.general.keycloak_client:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    state: present
    realm: master
    client_id: test
    id: d8b127a3-31f6-44c8-a7e4-4ab9a3e78d95
    name: this_is_a_test
    description: Description of this wonderful client
    root_url: https://www.example.com/
    admin_url: https://www.example.com/admin_url
    base_url: basepath
    enabled: true
    client_authenticator_type: client-secret
    secret: REALLYWELLKEPTSECRET
    redirect_uris:
      - https://www.example.com/*
      - http://localhost:8888/
    web_origins:
      - https://www.example.com/*
    not_before: 1507825725
    bearer_only: false
    consent_required: false
    standard_flow_enabled: true
    implicit_flow_enabled: false
    direct_access_grants_enabled: false
    service_accounts_enabled: false
    authorization_services_enabled: false
    public_client: false
    frontchannel_logout: false
    protocol: openid-connect
    full_scope_allowed: false
    node_re_registration_timeout: -1
    client_template: test
    use_template_config: false
    use_template_scope: false
    use_template_mappers: false
    always_display_in_console: true
    registered_nodes:
      node01.example.com: 1507828202
    registration_access_token: eyJWT_TOKEN
    surrogate_auth_required: false
    default_roles:
      - test01
      - test02
    authentication_flow_binding_overrides:
      browser: 4c90336b-bf1d-4b87-916d-3677ba4e5fbb
    protocol_mappers:
      - config:
          access.token.claim: true
          claim.name: "family_name"
          id.token.claim: true
          jsonType.label: String
          user.attribute: lastName
          userinfo.token.claim: true
        consentRequired: true
        consentText: "${familyName}"
        name: family name
        protocol: openid-connect
        protocolMapper: oidc-usermodel-property-mapper
      - config:
          attribute.name: Role
          attribute.nameformat: Basic
          single: false
        consentRequired: false
        name: role list
        protocol: saml
        protocolMapper: saml-role-list-mapper
    attributes:
      saml.authnstatement: true
      saml.client.signature: true
      saml.force.post.binding: true
      saml.server.signature: true
      saml.signature.algorithm: RSA_SHA256
      saml.signing.certificate: CERTIFICATEHERE
      saml.signing.private.key: PRIVATEKEYHERE
      saml_force_name_id_format: false
      saml_name_id_format: username
      saml_signature_canonicalization_method: "http://www.w3.org/2001/10/xml-exc-c14n#"
      user.info.response.signature.alg: RS256
      request.object.signature.alg: RS256
      use.jwks.url: true
      jwks.url: JWKS_URL_FOR_CLIENT_AUTH_JWT
      jwt.credential.certificate: JWT_CREDENTIAL_CERTIFICATE_FOR_CLIENT_AUTH
  delegate_to: localhost

[1mRETURN VALUES:[0m

   end_state  Representation of client after module execution (sample
              is truncated).
        returned: on success
        sample:
          adminUrl: http://www.example.com/admin_url
          attributes:
            request.object.signature.alg: RS256
        type: dict

   existing  Representation of existing client (sample is truncated).
        returned: always
        sample:
          adminUrl: http://www.example.com/admin_url
          attributes:
            request.object.signature.alg: RS256
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: Client testclient has been updated
        type: str

   proposed  Representation of proposed client.
        returned: always
        sample:
          clientId: test
        type: dict

