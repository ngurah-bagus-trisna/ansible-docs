> MODULE [1mcommunity.general.keycloak_component_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_component_info.py)

  This module retrieve information on component from Keycloak.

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

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   name    Name of the Component.
        default: null
        type: str

   parent_id  Container ID of the components.
        default: null
        type: str

   provider_type  Provider type of components.
                  Examples:
                  `org.keycloak.storage.UserStorageProvider',
                  `org.keycloak.services.clientregistration.policy.ClientRegistrationPolicy',
                  `org.keycloak.keys.KeyProvider',
                  `org.keycloak.userprofile.UserProfileProvider',
                  `org.keycloak.storage.ldap.mappers.LDAPStorageMapper'.
        default: null
        type: str

   [1mrealm[0m   The name of the realm.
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

[1mAUTHOR[0m: Andre Desrosiers (@desand01)

[1mEXAMPLES:[0m
- name: Retrive info of a UserStorageProvider named myldap
  community.general.keycloak_component_info:
    auth_keycloak_url: http://localhost:8080/auth
    auth_sername: admin
    auth_password: password
    auth_realm: master
    realm: myrealm
    name: myldap
    provider_type: org.keycloak.storage.UserStorageProvider

- name: Retrive key info component
  community.general.keycloak_component_info:
    auth_keycloak_url: http://localhost:8080/auth
    auth_sername: admin
    auth_password: password
    auth_realm: master
    realm: myrealm
    name: rsa-enc-generated
    provider_type: org.keycloak.keys.KeyProvider

- name: Retrive all component from realm master
  community.general.keycloak_component_info:
    auth_keycloak_url: http://localhost:8080/auth
    auth_sername: admin
    auth_password: password
    auth_realm: master
    realm: myrealm

- name: Retrive all sub components of parent component filter by type
  community.general.keycloak_component_info:
    auth_keycloak_url: http://localhost:8080/auth
    auth_sername: admin
    auth_password: password
    auth_realm: master
    realm: myrealm
    parent_id: "075ef2fa-19fc-4a6d-bf4c-249f57365fd2"
    provider_type: "org.keycloak.storage.ldap.mappers.LDAPStorageMapper"

[1mRETURN VALUES:[0m

   components  JSON representation of components.
        elements: dict
        returned: always
        type: list

