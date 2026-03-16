> MODULE [1mcommunity.general.keycloak_userprofile[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_userprofile.py)

  This module allows you to create, update, or delete Keycloak User
  Profiles using the Keycloak API. You can also customize the
  "Unmanaged Attributes" with it.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/24.0.5/rest-api/index.html. For
  compatibility reasons, the module also accepts the camelCase
  versions of the options.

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

   config  The configuration of the User Profile Provider.
        default: null
        type: dict
        suboptions:

           kc_user_profile_config  Define a declarative User Profile.
                                   See EXAMPLES for more context.
          aliases: [kcUserProfileConfig]
          default: null
          elements: dict
          type: list
          suboptions:

             attributes  A list of attributes to be included in the
                         User Profile.
            default: null
            elements: dict
            type: list
            suboptions:

               annotations  Annotations for the attribute.
              default: null
              type: dict

               [1mdisplay_name[0m  The display name of the attribute.
              aliases: [displayName]
              type: str

               group  Specifies the User Profile group where this
                      attribute will be added.
              default: null
              type: str

               multivalued  Whether the attribute can have multiple
                            values.
              default: false
              type: bool

               [1mname[0m  The name of the attribute.
              type: str

               permissions  The permissions for viewing and editing
                            the attribute.
              default: null
              type: dict
              suboptions:

                 edit  The roles that can edit the attribute.
                       Supported values are `admin' and `user'.
                default: [admin, user]
                elements: str
                type: list

                 view  The roles that can view the attribute.
                       Supported values are `admin' and `user'.
                default: [admin, user]
                elements: str
                type: list

               required  The roles that require this attribute.
              default: null
              type: dict
              suboptions:

                 roles  The roles for which this attribute is
                        required.
                        Supported values are `admin' and `user'.
                default: [user]
                elements: str
                type: list

               validations  The validations to be applied to the
                            attribute.
              default: null
              type: dict
              suboptions:

                 email  The email validation for the attribute.
                default: null
                type: dict

                 length  The length validation for the attribute.
                default: null
                type: dict
                suboptions:

                   [1mmax[0m  The maximum length of the attribute.
                  type: int

                   min  The minimum length of the attribute.
                  default: null
                  type: int

                 options  Validation to ensure the attribute matches
                          one of the provided options.
                default: null
                type: dict

                 pattern  The pattern validation for the attribute
                          using regular expressions.
                default: null
                type: dict

                 person_name_prohibited_characters  The prohibited
                                                    characters
                                                    validation for
                                                    person name
                                                    attributes.
                aliases: [personNameProhibitedCharacters]
                default: null
                type: dict

                 up_username_not_idn_homograph  The validation to
                                                prevent IDN homograph
                                                attacks in usernames.
                aliases: [upUsernameNotIdnHomograph]
                default: null
                type: dict

                 uri  The URI validation for the attribute.
                default: null
                type: dict

                 username_prohibited_characters  The prohibited
                                                 characters validation
                                                 for the username
                                                 attribute.
                aliases: [usernameProhibitedCharacters]
                default: null
                type: dict

             groups  A list of attribute groups to be included in the
                     User Profile.
            default: null
            elements: dict
            type: list
            suboptions:

               annotations  The annotations included in the group.
              default: null
              type: dict

               display_description  The display description for the
                                    group.
              aliases: [displayDescription]
              default: null
              type: str

               [1mdisplay_header[0m  The display header for the group.
              aliases: [displayHeader]
              type: str

               [1mname[0m  The name of the group.
              type: str

             unmanaged_attribute_policy  Policy for unmanaged
                                         attributes.
            aliases: [unmanagedAttributePolicy]
            choices: [ENABLED, ADMIN_EDIT, ADMIN_VIEW]
            default: null
            type: str

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   [1mparent_id[0m  The parent ID of the realm key. In practice the ID
              (name) of the realm.
        aliases: [parentId, realm]
        type: str

   provider_id  The name of the provider ID for the key (supported
                value is `declarative-user-profile').
        aliases: [providerId]
        choices: [declarative-user-profile]
        default: declarative-user-profile
        type: str

   provider_type  Component type for User Profile (only supported
                  value is
                  `org.keycloak.userprofile.UserProfileProvider').
        aliases: [providerType]
        choices: [org.keycloak.userprofile.UserProfileProvider]
        default: org.keycloak.userprofile.UserProfileProvider
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the User Profile provider.
           On `present', the User Profile provider will be created if
           it does not yet exist, or updated with the parameters you
           provide.
           On `absent', the User Profile provider will be removed if
           it exists.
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
      * Currently, only a single `declarative-user-profile'
        entry is supported for `provider_id' (design of the
        Keyckoak API). However, there can be multiple
        `config.kc_user_profile_config[].attributes[]' entries.

[1mAUTHOR[0m: Eike Waldt (@yeoldegrove)

[1mEXAMPLES:[0m
- name: Create a Declarative User Profile with default settings
  community.general.keycloak_userprofile:
    state: present
    parent_id: master
    config:
      kc_user_profile_config:
        - attributes:
            - name: username
              displayName: ${username}
              validations:
                length:
                  min: 3
                  max: 255
                username_prohibited_characters: {}
                up_username_not_idn_homograph: {}
              annotations: {}
              permissions:
                view:
                  - admin
                  - user
                edit: []
              multivalued: false
            - name: email
              displayName: ${email}
              validations:
                email: {}
                length:
                  max: 255
              annotations: {}
              required:
                roles:
                  - user
              permissions:
                view:
                  - admin
                  - user
                edit: []
              multivalued: false
            - name: firstName
              displayName: ${firstName}
              validations:
                length:
                  max: 255
                person_name_prohibited_characters: {}
              annotations: {}
              required:
                roles:
                  - user
              permissions:
                view:
                  - admin
                  - user
                edit: []
              multivalued: false
            - name: lastName
              displayName: ${lastName}
              validations:
                length:
                  max: 255
                person_name_prohibited_characters: {}
              annotations: {}
              required:
                roles:
                  - user
              permissions:
                view:
                  - admin
                  - user
                edit: []
              multivalued: false
          groups:
            - name: user-metadata
              displayHeader: User metadata
              displayDescription: Attributes, which refer to user metadata
              annotations: {}

- name: Delete a Keycloak User Profile Provider
  keycloak_userprofile:
    state: absent
    parent_id: master

# Unmanaged attributes are user attributes not explicitly defined in the User Profile
# configuration. By default, unmanaged attributes are "Disabled" and are not
# available from any context such as registration, account, and the
# administration console. By setting "Enabled", unmanaged attributes are fully
# recognized by the server and accessible through all contexts, useful if you are
# starting migrating an existing realm to the declarative User Profile
# and you don't have yet all user attributes defined in the User Profile configuration.
- name: Enable Unmanaged Attributes
  community.general.keycloak_userprofile:
    state: present
    parent_id: master
    config:
      kc_user_profile_config:
        - unmanagedAttributePolicy: ENABLED

# By setting "Only administrators can write", unmanaged attributes can be managed
# only through the administration console and API, useful if you have already
# defined any custom attribute that can be managed by users but you are unsure
# about adding other attributes that should only be managed by administrators.
- name: Enable ADMIN_EDIT on Unmanaged Attributes
  community.general.keycloak_userprofile:
    state: present
    parent_id: master
    config:
      kc_user_profile_config:
        - unmanagedAttributePolicy: ADMIN_EDIT

# By setting `Only administrators can view`, unmanaged attributes are read-only
# and only available through the administration console and API.
- name: Enable ADMIN_VIEW on Unmanaged Attributes
  community.general.keycloak_userprofile:
    state: present
    parent_id: master
    config:
      kc_user_profile_config:
        - unmanagedAttributePolicy: ADMIN_VIEW

[1mRETURN VALUES:[0m

   data    The data returned by the Keycloak API.
        returned: when state is present
        sample:
          '...': '...'
        type: dict

   msg     The output message generated by the module.
        returned: always
        sample: UserProfileProvider created successfully
        type: str

