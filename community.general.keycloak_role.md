> MODULE [1mcommunity.general.keycloak_role[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_role.py)

  This module allows you to add, remove or modify Keycloak roles using
  the Keycloak REST API. It requires access to the REST API using
  OpenID Connect; the user connecting and the client being used must
  have the requisite access rights. In a default Keycloak
  installation, admin-cli and an admin user would work, as would a
  separate client definition with the scope tailored to your needs and
  a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/8.0/rest-api/index.html.
  Attributes are multi-valued in the Keycloak API. All attributes are
  lists of individual values and will be returned that way by this
  module. You may pass single values for attributes when calling the
  module, and this will be translated into a list suitable for the
  API.

[1mOPTIONS[0m (red indicates it is required):

   attributes  A dict of key/value pairs to set as custom attributes
               for the role.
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

   client_id  If the role is a client role, the client ID under which
              it resides.
              If this parameter is absent, the role is considered a
              realm role.
        default: null
        type: str

   composite  If `true', the role is a composition of other realm
              and/or client role.
        default: false
        type: bool

   composites  List of roles to include to the composite realm role.
               If the composite role is a client role, the `clientId'
               (not ID of the client) must be specified.
        default: []
        elements: dict
        type: list
        suboptions:

           client_id  Client ID if the role is a client role. Do not
                      include this option for a REALM role.
                      Use the client ID you can see in the Keycloak
                      console, not the technical ID of the client.
          aliases: [clientId]
          default: null
          type: str

           [1mname[0m  Name of the role. This can be the name of a REALM
                 role or a client role.
          type: str

           state  Create the composite if present, remove it if
                  absent.
          choices: [present, absent]
          default: present
          type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   description  The role description.
        default: null
        type: str

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   [1mname[0m    Name of the role.
           This parameter is required.
        type: str

   realm   The Keycloak realm under which this role resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the role.
           On `present', the role will be created if it does not yet
           exist, or updated with the parameters you provide.
           On `absent', the role will be removed if it exists.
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

[1mAUTHOR[0m: Laurent Paumier (@laurpaum)

[1mEXAMPLES:[0m
- name: Create a Keycloak realm role, authentication with credentials
  community.general.keycloak_role:
    name: my-new-kc-role
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Create a Keycloak realm role, authentication with token
  community.general.keycloak_role:
    name: my-new-kc-role
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    token: TOKEN
  delegate_to: localhost

- name: Create a Keycloak client role
  community.general.keycloak_role:
    name: my-new-kc-role
    realm: MyCustomRealm
    client_id: MyClient
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Delete a Keycloak role
  community.general.keycloak_role:
    name: my-role-for-deletion
    state: absent
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Create a keycloak role with some custom attributes
  community.general.keycloak_role:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    name: my-new-role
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

   end_state  Representation of role after module execution (sample is
              truncated).
        returned: on success
        sample:
          attributes: {}
          clientRole: true
          composite: false
          containerId: 9f03eb61-a826-4771-a9fd-930e06d2d36a
          description: My updated client test role
          id: 561703dd-0f38-45ff-9a5a-0c978f794547
          name: myrole
        type: dict

   existing  Representation of existing role.
        returned: always
        sample:
          attributes: {}
          clientRole: true
          composite: false
          containerId: 9f03eb61-a826-4771-a9fd-930e06d2d36a
          description: My client test role
          id: 561703dd-0f38-45ff-9a5a-0c978f794547
          name: myrole
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: Role myrole has been updated
        type: str

   proposed  Representation of proposed role.
        returned: always
        sample:
          description: My updated test description
        type: dict

