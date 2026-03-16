> MODULE [1mcommunity.general.keycloak_client_rolescope[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_client_rolescope.py)

  This module allows you to add or remove Keycloak roles from clients
  scope using the Keycloak REST API. It requires access to the REST
  API using OpenID Connect; the user connecting and the client being
  used must have the requisite access rights. In a default Keycloak
  installation, admin-cli and an admin user would work, as would a
  separate client definition with the scope tailored to your needs and
  a user having the expected roles.
  Client `client_id' must have `full_scope_allowed' (of module
  community.general.keycloak_client) set to `false'.
  Attributes are multi-valued in the Keycloak API. All attributes are
  lists of individual values and will be returned that way by this
  module. You may pass single values for attributes when calling the
  module, and this will be translated into a list suitable for the
  API.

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

   [1mclient_id[0m  Roles provided in `role_names' while be added to this
              client scope.
        type: str

   client_scope_id  If the `role_names' are client role, the client ID
                    under which it resides.
                    If this parameter is absent, the roles are
                    considered a realm role.
        default: null
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   realm   The Keycloak realm under which clients resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   [1mrole_names[0m  Names of roles to manipulate.
               If `client_scope_id' is present, all roles must be
               under this client.
               If `client_scope_id' is absent, all roles must be under
               the realm.
        elements: str
        type: list

   state   State of the role mapping.
           On `present', all roles in `role_names' will be mapped if
           not exists yet.
           On `absent', all roles mapping in `role_names' will be
           removed if it exists.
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

[1mAUTHOR[0m: Andre Desrosiers (@desand01)

[1mEXAMPLES:[0m
- name: Add roles to public client scope
  community.general.keycloak_client_rolescope:
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: MyCustomRealm
    client_id: frontend-client-public
    client_scope_id: backend-client-private
    role_names:
      - backend-role-admin
      - backend-role-user

- name: Remove roles from public client scope
  community.general.keycloak_client_rolescope:
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: MyCustomRealm
    client_id: frontend-client-public
    client_scope_id: backend-client-private
    role_names:
      - backend-role-admin
    state: absent

- name: Add realm roles to public client scope
  community.general.keycloak_client_rolescope:
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: MyCustomRealm
    client_id: frontend-client-public
    role_names:
      - realm-role-admin
      - realm-role-user

[1mRETURN VALUES:[0m

   end_state  Representation of role role scope after module
              execution.
        elements: dict
        returned: on success
        sample: [{clientRole: false, composite: false, containerId: MyCustomRealm, id: 47293104-59a6-46f0-b460-2e9e3c9c424c,
            name: backend-role-admin}, {clientRole: false, composite: false, containerId: MyCustomRealm,
            id: 39c62a6d-542c-4715-92d2-41021eb33967, name: backend-role-user}]
        type: list

   msg     Message as to what action was taken.
        returned: always
        sample: Client role scope for frontend-client-public has been updated
        type: str

