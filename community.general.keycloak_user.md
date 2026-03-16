> MODULE [1mcommunity.general.keycloak_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_user.py)

  This module creates, removes, or updates Keycloak users.

[1mOPTIONS[0m (red indicates it is required):

   access  List user access.
        default: null
        type: dict

   attributes  List of user attributes.
        default: null
        elements: dict
        type: list
        suboptions:

           name  Name of the attribute.
          default: null
          type: str

           state  Control whether the attribute must exists or not.
          choices: [present, absent]
          default: present
          type: str

           values  Values for the attribute as list.
          default: null
          elements: str
          type: list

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
        aliases: []
        default: null
        type: str

   client_consents  Client Authenticator Type.
        aliases: [clientConsents]
        default: []
        elements: dict
        type: list
        suboptions:

           [1mclient_id[0m  Client ID of the client role. Not the technical
                      ID of the client.
          aliases: [clientId]
          type: str

           [1mroles[0m  List of client roles to assign to the user.
          elements: str
          type: list

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   credentials  User credentials.
        default: []
        elements: dict
        type: list
        suboptions:

           temporary  If `true', the users are required to reset their
                      credentials at next login.
          default: false
          type: bool

           [1mtype[0m  Credential type.
          type: str

           [1mvalue[0m  Value of the credential.
          type: str

   disableable_credential_types  List user Credential Type.
        aliases: [disableableCredentialTypes]
        default: []
        elements: str
        type: list

   email   User email.
        default: null
        type: str

   email_verified  Check the validity of user email.
        aliases: [emailVerified]
        default: false
        type: bool

   enabled  Enabled user.
        default: null
        type: bool

   federated_identities  List of IDPs of user.
        aliases: [federatedIdentities]
        default: []
        elements: str
        type: list

   federation_link  Federation Link.
        aliases: [federationLink]
        default: null
        type: str

   first_name  The user's first name.
        aliases: [firstName]
        default: null
        type: str

   force   If `true', allows to remove user and recreate it.
        default: false
        type: bool

   groups  List of groups for the user.
        default: []
        elements: dict
        type: list
        suboptions:

           name  Name of the group.
          default: null
          type: str

           state  Control whether the user must be member of this
                  group or not.
          choices: [present, absent]
          default: present
          type: str

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   id      ID of the user on the Keycloak server if known.
        default: null
        type: str

   last_name  The user's last name.
        aliases: [lastName]
        default: null
        type: str

   origin  User origin.
        default: null
        type: str

   realm   The name of the realm in which is the client.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   required_actions  RequiredActions user Auth.
        aliases: [requiredActions]
        default: []
        elements: str
        type: list

   self    User self administration.
        default: null
        type: str

   service_account_client_id  Description of the client Application.
        aliases: [serviceAccountClientId]
        default: null
        type: str

   state   Control whether the user should exists or not.
        choices: [present, absent]
        default: present
        type: str

   token   Authentication token for Keycloak API.
        default: null
        type: str

   [1musername[0m  Username for the user.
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
      * The module does not modify the user ID of an existing
        user.

[1mAUTHOR[0m: Philippe Gauthier (@elfelip)

[1mEXAMPLES:[0m
- name: Create a user user1
  community.general.keycloak_user:
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: admin
    auth_password: password
    realm: master
    username: user1
    firstName: user1
    lastName: user1
    email: user1
    enabled: true
    emailVerified: false
    credentials:
      - type: password
        value: password
        temporary: false
    attributes:
      - name: attr1
        values:
          - value1
        state: present
      - name: attr2
        values:
          - value2
        state: absent
    groups:
      - name: group1
        state: present
    state: present

- name: Re-create a User
  community.general.keycloak_user:
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: admin
    auth_password: password
    realm: master
    username: user1
    firstName: user1
    lastName: user1
    email: user1
    enabled: true
    emailVerified: false
    credentials:
      - type: password
        value: password
        temporary: false
    attributes:
      - name: attr1
        values:
          - value1
        state: present
      - name: attr2
        values:
          - value2
        state: absent
    groups:
      - name: group1
        state: present
    state: present

- name: Re-create a User
  community.general.keycloak_user:
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: admin
    auth_password: password
    realm: master
    username: user1
    firstName: user1
    lastName: user1
    email: user1
    enabled: true
    emailVerified: false
    credentials:
      - type: password
        value: password
        temporary: false
    attributes:
      - name: attr1
        values:
          - value1
        state: present
      - name: attr2
        values:
          - value2
        state: absent
    groups:
      - name: group1
        state: present
    state: present
    force: true

- name: Remove User
  community.general.keycloak_user:
    auth_keycloak_url: http://localhost:8080/auth
    auth_username: admin
    auth_password: password
    realm: master
    username: user1
    state: absent

[1mRETURN VALUES:[0m

   changed  Return `true' if the operation changed the user on the
            keycloak server, `false' otherwise.
        returned: always
        type: bool

   end_state  Representation of the user after module execution.
        returned: on success
        type: dict

   existing  Representation of the existing user.
        returned: on success
        type: dict

   msg     Message as to what action was taken.
        returned: always
        sample: User f18c709c-03d6-11ee-970b-c74bf2721112 created
        type: str

   proposed  Representation of the proposed user.
        returned: on success
        type: dict

