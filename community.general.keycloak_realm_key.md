> MODULE [1mcommunity.general.keycloak_realm_key[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_realm_key.py)

  This module allows the administration of Keycloak realm keys using
  the Keycloak REST API. It requires access to the REST API using
  OpenID Connect; the user connecting and the realm being used must
  have the requisite access rights. In a default Keycloak
  installation, admin-cli and an admin user would work, as would a
  separate realm definition with the scope tailored to your needs and
  a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/8.0/rest-api/index.html. Aliases
  are provided so camelCased versions can be used as well.
  This module is unable to detect changes to the actual cryptographic
  key after importing it. However, if some other property is changed
  alongside the cryptographic key, then the key will also get changed
  as a side-effect, as the JSON payload needs to include the private
  key. This can be considered either a bug or a feature, as the
  alternative would be to always update the realm key whether it has
  changed or not.
  If certificate is not explicitly provided it will be dynamically
  created by Keycloak. Therefore comparing the current state of the
  certificate to the desired state (which may be empty) is not
  possible.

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

   config  Dict specifying the key and its properties.
        default: null
        type: dict
        suboptions:

           active  Whether they key is active or inactive. Not to be
                   confused with the state of the Ansible resource
                   managed by the `state' parameter.
          default: true
          type: bool

           algorithm  Key algorithm.
                      The values `RS384', `RS512', `PS256', `PS384',
                      `PS512', `RSA1_5', `RSA-OAEP', `RSA-OAEP-256'
                      have been added in community.general 8.2.0.
          choices: [RS256, RS384, RS512, PS256, PS384, PS512, RSA1_5, RSA-OAEP, RSA-OAEP-256]
          default: RS256
          type: str

           [1mcertificate[0m  A certificate signed with the private key as
                        an ASCII string. Contents of the key must
                        match `config.algorithm' and `provider_id'.
                        If you want Keycloak to automatically generate
                        a certificate using your private key then set
                        this to an empty string.
          type: str

           enabled  Whether the key is enabled or disabled. Not to be
                    confused with the state of the Ansible resource
                    managed by the `state' parameter.
          default: true
          type: bool

           [1mpriority[0m  The priority of the key.
          type: int

           [1mprivate_key[0m  The private key as an ASCII string. Contents
                        of the key must match `config.algorithm' and
                        `provider_id'.
                        Please note that the module cannot detect
                        whether the private key specified differs from
                        the current state's private key. Use
                        `force=true' to force the module to update the
                        private key if you expect it to be updated.
          type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   force   Enforce the state of the private key and certificate. This
           is not automatically the case as this module is unable to
           determine the current state of the private key and thus
           cannot trigger an update based on an actual divergence.
           That said, a private key update may happen even if force is
           false as a side-effect of other changes.
        default: false
        type: bool

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   [1mname[0m    Name of the realm key to create.
        type: str

   [1mparent_id[0m  The parent_id of the realm key. In practice the name of
              the realm.
        type: str

   provider_id  The name of the "provider ID" for the key.
                The value `rsa-enc' has been added in
                community.general 8.2.0.
        choices: [rsa, rsa-enc]
        default: rsa
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the keycloak realm key.
           On `present', the realm key will be created (or updated if
           it exists already).
           On `absent', the realm key will be removed if it exists.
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
        support: partial

        [4maction_group:[0m
        description: Use `group/community.general.keycloak' in `module_defaults' to set
          defaults for this module.
        membership:
        - community.general.keycloak
        support: full
        version_added: 10.2.0
        version_added_collection: community.general

[1mNOTES:[0m
      * Current value of the private key cannot be fetched from
        Keycloak. Therefore comparing its desired state to the
        current state is not possible.
      * If certificate is not explicitly provided it will be
        dynamically created by Keycloak. Therefore comparing the
        current state of the certificate to the desired state
        (which may be empty) is not possible.
      * Due to the private key and certificate options the
        module is [1mnot fully idempotent[0m. You can use
        `force=true' to force the module to always update if you
        know that the private key might have changed.

[1mAUTHOR[0m: Samuli Seppänen (@mattock)

[1mEXAMPLES:[0m
- name: Manage Keycloak realm key (certificate autogenerated by Keycloak)
  community.general.keycloak_realm_key:
    name: custom
    state: present
    parent_id: master
    provider_id: rsa
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: keycloak
    auth_password: keycloak
    auth_realm: master
    config:
      private_key: "{{ private_key }}"
      certificate: ""
      enabled: true
      active: true
      priority: 120
      algorithm: RS256
- name: Manage Keycloak realm key and certificate
  community.general.keycloak_realm_key:
    name: custom
    state: present
    parent_id: master
    provider_id: rsa
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: keycloak
    auth_password: keycloak
    auth_realm: master
    config:
      private_key: "{{ private_key }}"
      certificate: "{{ certificate }}"
      enabled: true
      active: true
      priority: 120
      algorithm: RS256

[1mRETURN VALUES:[0m

   end_state  Representation of the keycloak_realm_key after module
              execution.
        returned: on success
        type: dict
        contains:

           config  Realm key configuration.
          returned: when `state=present'
          sample:
            active:
            - 'true'
            algorithm:
            - RS256
            enabled:
            - 'true'
            priority:
            - '140'
          type: dict

           id  ID of the realm key.
          returned: when `state=present'
          sample: 5b7ec13f-99da-46ad-8326-ab4c73cf4ce4
          type: str

           name  Name of the realm key.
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

   msg     Message as to what action was taken.
        returned: always
        type: str

