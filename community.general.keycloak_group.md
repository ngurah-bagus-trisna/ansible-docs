> MODULE [1mcommunity.general.keycloak_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_group.py)

  This module allows you to add, remove or modify Keycloak groups
  using the Keycloak REST API. It requires access to the REST API
  using OpenID Connect; the user connecting and the client being used
  must have the requisite access rights. In a default Keycloak
  installation, admin-cli and an admin user would work, as would a
  separate client definition with the scope tailored to your needs and
  a user having the expected roles.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/20.0.2/rest-api/index.html.
  Attributes are multi-valued in the Keycloak API. All attributes are
  lists of individual values and will be returned that way by this
  module. You may pass single values for attributes when calling the
  module, and this will be translated into a list suitable for the
  API.
  When updating a group, where possible provide the group ID to the
  module. This removes a lookup to the API to translate the name into
  the group ID.

[1mOPTIONS[0m (red indicates it is required):

   attributes  A dict of key/value pairs to set as custom attributes
               for the group.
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

   connection_timeout  Controls the HTTP connections timeout period
                       (in seconds) to Keycloak API.
        default: 10
        type: int

   http_agent  Configures the HTTP User-Agent header.
        default: Ansible
        type: str

   id      The unique identifier for this group.
           This parameter is not required for updating or deleting a
           group but providing it will reduce the number of API calls
           required.
        default: null
        type: str

   name    Name of the group.
           This parameter is required only when creating or updating
           the group.
        default: null
        type: str

   parents  List of parent groups for the group to handle sorted top
            to bottom.
            Set this to create a group as a subgroup of another group
            or groups (parents) or when accessing an existing subgroup
            by name.
            Not necessary to set when accessing an existing subgroup
            by its `ID' because in that case the group can be directly
            queried without necessarily knowing its parent(s).
        default: null
        elements: dict
        type: list
        suboptions:

           id  Identify parent by ID.
               Needs less API calls than using `parents[].name'.
               A deep parent chain can be started at any point when
               first given parent is given as ID.
               Note that in principle both ID and name can be
               specified at the same time but current implementation
               only always use just one of them, with ID being
               preferred.
          default: null
          type: str

           name  Identify parent by name.
                 Needs more internal API calls than using
                 `parents[].id' to map names to ID's under the hood.
                 When giving a parent chain with only names it must be
                 complete up to the top.
                 Note that in principle both ID and name can be
                 specified at the same time but current implementation
                 only always use just one of them, with ID being
                 preferred.
          default: null
          type: str

   realm   They Keycloak realm under which this group resides.
        default: master
        type: str

   refresh_token  Authentication refresh token for Keycloak API.
        default: null
        type: str

   state   State of the group.
           On `present', the group will be created if it does not yet
           exist, or updated with the parameters you provide.
           On `absent', the group will be removed if it exists. Be
           aware that absenting a group with subgroups will
           automatically delete all its subgroups too.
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
      * Presently, the `end_state.realmRoles',
        `end_state.clientRoles', and `end_state.access'
        attributes returned by the Keycloak API are read-only
        for groups. This limitation will be removed in a later
        version of this module.

[1mAUTHOR[0m: Adam Goossens (@adamgoossens)

[1mEXAMPLES:[0m
- name: Create a Keycloak group, authentication with credentials
  community.general.keycloak_group:
    name: my-new-kc-group
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  register: result_new_kcgrp
  delegate_to: localhost

- name: Create a Keycloak group, authentication with token
  community.general.keycloak_group:
    name: my-new-kc-group
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    token: TOKEN
  delegate_to: localhost

- name: Delete a keycloak group
  community.general.keycloak_group:
    id: '9d59aa76-2755-48c6-b1af-beb70a82c3cd'
    state: absent
    realm: MyCustomRealm
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Delete a Keycloak group based on name
  community.general.keycloak_group:
    name: my-group-for-deletion
    state: absent
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Update the name of a Keycloak group
  community.general.keycloak_group:
    id: '9d59aa76-2755-48c6-b1af-beb70a82c3cd'
    name: an-updated-kc-group-name
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
  delegate_to: localhost

- name: Create a keycloak group with some custom attributes
  community.general.keycloak_group:
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    name: my-new_group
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

- name: Create a Keycloak subgroup of a base group (using parent name)
  community.general.keycloak_group:
    name: my-new-kc-group-sub
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    parents:
      - name: my-new-kc-group
  register: result_new_kcgrp_sub
  delegate_to: localhost

- name: Create a Keycloak subgroup of a base group (using parent id)
  community.general.keycloak_group:
    name: my-new-kc-group-sub2
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    parents:
      - id: "{{ result_new_kcgrp.end_state.id }}"
  delegate_to: localhost

- name: Create a Keycloak subgroup of a subgroup (using parent names)
  community.general.keycloak_group:
    name: my-new-kc-group-sub-sub
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    parents:
      - name: my-new-kc-group
      - name: my-new-kc-group-sub
  delegate_to: localhost

- name: Create a Keycloak subgroup of a subgroup (using direct parent id)
  community.general.keycloak_group:
    name: my-new-kc-group-sub-sub
    realm: MyCustomRealm
    state: present
    auth_client_id: admin-cli
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    parents:
      - id: "{{ result_new_kcgrp_sub.end_state.id }}"
  delegate_to: localhost

[1mRETURN VALUES:[0m

   end_state  Representation of the group after module execution
              (sample is truncated).
        returned: on success
        type: complex
        contains:

           access  A dict describing the accesses you have to this
                   group based on the credentials used.
          returned: always
          sample:
            manage: true
            manageMembership: true
            view: true
          type: dict

           attributes  Attributes applied to this group.
          returned: always
          sample:
            attr1:
            - val1
            - val2
            - val3
          type: dict

           clientRoles  A list of client-level roles granted to this
                        group.
          returned: always
          sample: []
          type: list

           id  GUID that identifies the group.
          returned: always
          sample: 23f38145-3195-462c-97e7-97041ccea73e
          type: str

           name  Name of the group.
          returned: always
          sample: grp-test-123
          type: str

           path  URI path to the group.
          returned: always
          sample: /grp-test-123
          type: str

           realmRoles  An array of the realm-level roles granted to
                       this group.
          returned: always
          sample: []
          type: list

           subGroups  A list of groups that are children of this
                      group. These groups will have the same
                      parameters as documented here.
          returned: always
          type: list

   msg     Message as to what action was taken.
        returned: always
        type: str

