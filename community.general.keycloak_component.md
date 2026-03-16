> MODULE [1mcommunity.general.keycloak_component[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_component.py)

  This module allows the administration of Keycloak components using
  the Keycloak REST API. It requires access to the REST API using
  OpenID Connect; the user connecting and the realm being used must
  have the requisite access rights. In a default Keycloak
  installation, `admin-cli' and an `admin' user would work, as would a
  separate realm definition with the scope tailored to your needs and
  a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/latest/rest-api/index.html.
  Aliases are provided so camelCased versions can be used as well.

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

   config  Configuration properties for the provider.
           Contents vary depending on the provider type.
        default: null
        type: dict

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   [1mname[0m    Name of the component to create.
        type: str

   [1mparent_id[0m  The parent_id of the component. In practice the ID
              (name) of the realm.
        type: str

   [1mprovider_id[0m  The name of the "provider ID" for the key.
        type: str

   [1mprovider_type[0m  The name of the "provider type" for the key. That
                  is, `org.keycloak.storage.UserStorageProvider',
                  `org.keycloak.userprofile.UserProfileProvider', ...
                  See
                  https://www.keycloak.org/docs/latest/server_development/index.html#_providers.
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the Keycloak component.
           On `present', the component will be created (or updated if
           it exists already).
           On `absent', the component will be removed if it exists.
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

[1mAUTHOR[0m: Björn Bösel (@fivetide)

[1mEXAMPLES:[0m
- name: Manage Keycloak User Storage Provider
  community.general.keycloak_component:
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: keycloak
    auth_password: keycloak
    auth_realm: master
    name: my storage provider
    state: present
    parent_id: some_realm
    provider_id: my storage
    provider_type: "org.keycloak.storage.UserStorageProvider"
    config:
      myCustomKey: "my_custom_key"
      cachePolicy: "NO_CACHE"
      enabled: true

[1mRETURN VALUES:[0m

   end_state  Representation of the keycloak_component after module
              execution.
        returned: on success
        type: dict
        contains:

           config  Component configuration.
          type: dict

           id  ID of the component.
          returned: when `state=present'
          sample: 5b7ec13f-99da-46ad-8326-ab4c73cf4ce4
          type: str

           name  Name of the component.
          returned: when `state=present'
          sample: mykey
          type: str

           parentId  ID of the realm this key belongs to.
          returned: when `state=present'
          sample: myrealm
          type: str

           providerId  The ID of the key provider.
          returned: when `state=present'
          sample: rsa
          type: str

           providerType  The type of provider.
          returned: when `state=present'
          type: str

