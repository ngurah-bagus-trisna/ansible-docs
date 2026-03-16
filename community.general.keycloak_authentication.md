> MODULE [1mcommunity.general.keycloak_authentication[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_authentication.py)

  This module actually can only make a copy of an existing
  authentication flow, add an execution to it and configure it.
  It can also delete the flow.

[1mOPTIONS[0m (red indicates it is required):

   [1malias[0m   Alias for the authentication flow.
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

   authenticationExecutions  Configuration structure for the
                             executions.
        default: null
        elements: dict
        type: list
        suboptions:

           authenticationConfig  Describe the config of the
                                 authentication.
          default: null
          type: dict

           displayName  Name of the execution or subflow to create or
                        update.
          default: null
          type: str

           flowAlias  Alias of parent flow.
          default: null
          type: str

           index  Priority order of the execution.
          default: null
          type: int

           providerId  `providerID' for the new flow when not copied
                       from an existing flow.
          default: null
          type: str

           requirement  Control status of the subflow or execution.
          choices: [REQUIRED, ALTERNATIVE, DISABLED, CONDITIONAL]
          default: null
          type: str

           subFlowType  For new subflows, optionally specify the type.
                        Is only used at creation.
          choices: [basic-flow, form-flow]
          default: basic-flow
          type: str
          added in: version 6.6.0 of community.general

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   copyFrom  `flowAlias' of the authentication flow to use for the
             copy.
        default: null
        type: str

   description  Description of the flow.
        default: null
        type: str

   force   If `true', allows to remove the authentication flow and
           recreate it.
        default: false
        type: bool

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   providerId  `providerId' for the new flow when not copied from an
               existing flow.
        choices: [basic-flow, client-flow]
        default: null
        type: str

   [1mrealm[0m   The name of the realm in which is the authentication.
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   Control if the authentication flow must exists or not.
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

[1mAUTHOR[0m: Philippe Gauthier (@elfelip), Gaëtan Daubresse (@Gaetan2907)

[1mEXAMPLES:[0m
- name: Create an authentication flow from first broker login and add an execution to it.
  community.general.keycloak_authentication:
    auth_keycloak_url: http://localhost:8080/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: master
    alias: "Copy of first broker login"
    copyFrom: "first broker login"
    authenticationExecutions:
      - providerId: "test-execution1"
        requirement: "REQUIRED"
        authenticationConfig:
          alias: "test.execution1.property"
          config:
          test1.property: "value"
      - providerId: "test-execution2"
        requirement: "REQUIRED"
        authenticationConfig:
          alias: "test.execution2.property"
          config:
          test2.property: "value"
    state: present

- name: Re-create the authentication flow
  community.general.keycloak_authentication:
    auth_keycloak_url: http://localhost:8080/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: master
    alias: "Copy of first broker login"
    copyFrom: "first broker login"
    authenticationExecutions:
      - providerId: "test-provisioning"
        requirement: "REQUIRED"
        authenticationConfig:
          alias: "test.provisioning.property"
          config:
          test.provisioning.property: "value"
    state: present
    force: true

- name: Create an authentication flow with subflow containing an execution.
  community.general.keycloak_authentication:
    auth_keycloak_url: http://localhost:8080/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: master
    alias: "Copy of first broker login"
    copyFrom: "first broker login"
    authenticationExecutions:
      - providerId: "test-execution1"
        requirement: "REQUIRED"
      - displayName: "New Subflow"
        requirement: "REQUIRED"
      - providerId: "auth-cookie"
        requirement: "REQUIRED"
        flowAlias: "New Sublow"
    state: present

- name: Remove authentication.
  community.general.keycloak_authentication:
    auth_keycloak_url: http://localhost:8080/auth
    auth_realm: master
    auth_username: admin
    auth_password: password
    realm: master
    alias: "Copy of first broker login"
    state: absent

[1mRETURN VALUES:[0m

   end_state  Representation of the authentication after module
              execution.
        returned: on success
        sample:
          alias: Copy of first broker login
          authenticationExecutions:
          - alias: review profile config
            authenticationConfig:
              alias: review profile config
              config:
                update.profile.on.first.login: missing
              id: 6f09e4fb-aad4-496a-b873-7fa9779df6d7
            configurable: true
            displayName: Review Profile
            id: 8f77dab8-2008-416f-989e-88b09ccf0b4c
            index: 0
            level: 0
            providerId: idp-review-profile
            requirement: REQUIRED
            requirementChoices:
            - REQUIRED
            - ALTERNATIVE
            - DISABLED
          builtIn: false
          description: Actions taken after first broker login with identity provider account,
            which is not yet linked to any Keycloak account
          id: bc228863-5887-4297-b898-4d988f8eaa5c
          providerId: basic-flow
          topLevel: true
        type: dict

   msg     Message as to what action was taken.
        returned: always
        type: str

