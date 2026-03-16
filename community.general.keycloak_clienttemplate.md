> MODULE [1mcommunity.general.keycloak_clienttemplate[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_clienttemplate.py)

  This module allows the administration of Keycloak client templates
  using the Keycloak REST API. It requires access to the REST API
  using OpenID Connect; the user connecting and the client being used
  must have the requisite access rights. In a default Keycloak
  installation, admin-cli and an admin user would work, as would a
  separate client definition with the scope tailored to your needs and
  a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/8.0/rest-api/index.html.
  The Keycloak API does not always enforce for only sensible settings
  to be used -- you can set SAML-specific settings on an OpenID
  Connect client for instance and the other way around. Be careful. If
  you do not specify a setting, usually a sensible default is chosen.

[1mOPTIONS[0m (red indicates it is required):

   attributes  A dict of further attributes for this client template.
               This can contain various configuration settings, though
               in the default installation of Keycloak as of 3.4, none
               are documented or known, so this is usually empty.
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

   description  Description of the client template in Keycloak.
        default: null
        type: str

   full_scope_allowed  Is the "Full Scope Allowed" feature set for
                       this client template or not. This is
                       `fullScopeAllowed' in the Keycloak REST API.
        default: null
        type: bool

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   id      ID of client template to be worked on. This is usually a
           UUID.
        default: null
        type: str

   name    Name of the client template.
        default: null
        type: str

   protocol  Type of client template.
             The `docker-v2' value was added in community.general
             8.6.0.
        choices: [openid-connect, saml, docker-v2]
        default: null
        type: str

   protocol_mappers  A list of dicts defining protocol mappers for
                     this client template. This is `protocolMappers'
                     in the Keycloak REST API.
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

   realm   Realm this client template is found in.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the client template.
           On `present', the client template will be created (or
           updated if it exists already).
           On `absent', the client template will be removed if it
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

[1mNOTES:[0m
      * The Keycloak REST API defines further fields (namely
        `bearerOnly', `consentRequired', `standardFlowEnabled',
        `implicitFlowEnabled', `directAccessGrantsEnabled',
        `serviceAccountsEnabled', `publicClient', and
        `frontchannelLogout') which, while available with
        keycloak_client, do not have any effect on Keycloak
        client-templates and are discarded if supplied with an
        API request changing client-templates. As such, they are
        not available through this module.

[1mAUTHOR[0m: Eike Frost (@eikef)

[1mEXAMPLES:[0m
- name: Create or update Keycloak client template (minimal), authentication with credentials
  community.general.keycloak_client:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: master
    name: this_is_a_test
  delegate_to: localhost

- name: Create or update Keycloak client template (minimal), authentication with token
  community.general.keycloak_clienttemplate:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    token: TOKEN
    realm: master
    name: this_is_a_test
  delegate_to: localhost

- name: Delete Keycloak client template
  community.general.keycloak_client:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: master
    state: absent
    name: test01
  delegate_to: localhost

- name: Create or update Keycloak client template (with a protocol mapper)
  community.general.keycloak_client:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: master
    name: this_is_a_test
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
    full_scope_allowed: false
    id: bce6f5e9-d7d3-4955-817e-c5b7f8d65b3f
  delegate_to: localhost

[1mRETURN VALUES:[0m

   end_state  Representation of client template after module execution
              (sample is truncated).
        returned: on success
        sample:
          description: test01
          fullScopeAllowed: false
          id: 9c3712ab-decd-481e-954f-76da7b006e5f
          name: test01
          protocol: saml
        type: dict

   existing  Representation of existing client template (sample is
             truncated).
        returned: always
        sample:
          description: test01
          fullScopeAllowed: false
          id: 9c3712ab-decd-481e-954f-76da7b006e5f
          name: test01
          protocol: saml
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: Client template testclient has been updated
        type: str

   proposed  Representation of proposed client template.
        returned: always
        sample:
          name: test01
        type: dict

