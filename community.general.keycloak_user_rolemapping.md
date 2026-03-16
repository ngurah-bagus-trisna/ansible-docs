> MODULE [1mcommunity.general.keycloak_user_rolemapping[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_user_rolemapping.py)

  This module allows you to add, remove or modify Keycloak
  user_rolemapping with the Keycloak REST API. It requires access to
  the REST API using OpenID Connect; the user connecting and the
  client being used must have the requisite access rights. In a
  default Keycloak installation, admin-cli and an admin user would
  work, as would a separate client definition with the scope tailored
  to your needs and a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/8.0/rest-api/index.html.
  Attributes are multi-valued in the Keycloak API. All attributes are
  lists of individual values and will be returned that way by this
  module. You may pass single values for attributes when calling the
  module, and this will be translated into a list suitable for the
  API.
  When updating a user_rolemapping, where possible provide the role ID
  to the module. This removes a lookup to the API to translate the
  name into the role ID.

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

   cid     ID of the client to be mapped.
           This parameter is not required for updating or deleting the
           rolemapping but providing it will reduce the number of API
           calls required.
        default: null
        type: str

   client_id  Name of the client to be mapped (different than `cid').
              This parameter is required if `cid' is not provided (can
              be replaced by `cid' to reduce the number of API calls
              that must be made).
        default: null
        type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   realm   They Keycloak realm under which this role_representation
           resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   roles   Roles to be mapped to the user.
        default: null
        elements: dict
        type: list
        suboptions:

           id  The unique identifier for this role_representation.
               This parameter is not required for updating or deleting
               a role_representation but providing it will reduce the
               number of API calls required.
          default: null
          type: str

           name  Name of the role representation.
                 This parameter is required only when creating or
                 updating the role_representation.
          default: null
          type: str

   service_account_user_client_id  Client ID of the
                                   service-account-user to be mapped.
                                   This parameter is not required for
                                   updating or deleting the
                                   rolemapping but providing it will
                                   reduce the number of API calls
                                   required.
        default: null
        type: str

   state   State of the user_rolemapping.
           On `present', the user_rolemapping will be created if it
           does not yet exist, or updated with the parameters you
           provide.
           On `absent', the user_rolemapping will be removed if it
           exists.
        choices: [present, absent]
        default: present
        type: str

   target_username  Username of the user roles are mapped to.
                    This parameter is not required (can be replaced by
                    uid for less API call).
        default: null
        type: str

   token   Authentication token for Keycloak API.
        default: null
        type: str

   uid     ID of the user to be mapped.
           This parameter is not required for updating or deleting the
           rolemapping but providing it will reduce the number of API
           calls required.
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

[1mAUTHOR[0m: Dušan Marković (@bratwurzt)

[1mEXAMPLES:[0m
- name: Map a client role to a user, authentication with credentials
  community.general.keycloak_user_rolemapping:
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    state: present
    client_id: client1
    user_id: user1Id
    roles:
      - name: role_name1
        id: role_id1
      - name: role_name2
        id: role_id2
  delegate_to: localhost

- name: Map a client role to a service account user for a client, authentication with credentials
  community.general.keycloak_user_rolemapping:
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    state: present
    client_id: client1
    service_account_user_client_id: clientIdOfServiceAccount
    roles:
      - name: role_name1
        id: role_id1
      - name: role_name2
        id: role_id2
  delegate_to: localhost

- name: Map a client role to a user, authentication with token
  community.general.keycloak_user_rolemapping:
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    token: TOKEN
    state: present
    client_id: client1
    target_username: user1
    roles:
      - name: role_name1
        id: role_id1
      - name: role_name2
        id: role_id2
  delegate_to: localhost

- name: Unmap client role from a user
  community.general.keycloak_user_rolemapping:
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    state: absent
    client_id: client1
    uid: 70e3ae72-96b6-11e6-9056-9737fd4d0764
    roles:
      - name: role_name1
        id: role_id1
      - name: role_name2
        id: role_id2
  delegate_to: localhost

[1mRETURN VALUES:[0m

   end_state  Representation of client role mapping after module
              execution.
              The sample is truncated.
        returned: on success
        sample:
          adminUrl: http://www.example.com/admin_url
          attributes:
            request.object.signature.alg: RS256
        type: dict

   existing  Representation of existing client role mapping.
             The sample is truncated.
        returned: always
        sample:
          adminUrl: http://www.example.com/admin_url
          attributes:
            request.object.signature.alg: RS256
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: Role role1 assigned to user user1.
        type: str

   proposed  Representation of proposed client role mapping.
        returned: always
        sample:
          clientId: test
        type: dict

