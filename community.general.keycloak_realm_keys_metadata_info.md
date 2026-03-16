> MODULE [1mcommunity.general.keycloak_realm_keys_metadata_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_realm_keys_metadata_info.py)

  This module allows you to get Keycloak realm keys metadata using the
  Keycloak REST API.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/latest/rest-api/index.html.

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

   realm   They Keycloak realm to fetch keys metadata.
        default: master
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

[1mAUTHOR[0m: Thomas Bach (@thomasbach-dev)

[1mEXAMPLES:[0m
- name: Fetch Keys metadata
  community.general.keycloak_realm_keys_metadata_info:
    auth_keycloak_url: https://auth.example.com/auth
    auth_realm: master
    auth_username: USERNAME
    auth_password: PASSWORD
    realm: MyCustomRealm
  delegate_to: localhost
  register: keycloak_keys_metadata

- name: Write the Keycloak keys certificate into a file
  ansible.builtin.copy:
    dest: /tmp/keycloak.cert
    content: |
      {{ keys_metadata['keycloak_keys_metadata']['keys']
      | selectattr('algorithm', 'equalto', 'RS256')
      | map(attribute='certificate')
      | first
      }}
  delegate_to: localhost

[1mRETURN VALUES:[0m

   keys_metadata  Representation of the realm keys metadata (see
                  https://www.keycloak.org/docs-api/latest/rest-api/index.html#KeysMetadataRepresentation).
        returned: always
        type: dict
        contains:

           active  A mapping (that is, a dict) from key algorithms to
                   UUIDs.
          returned: always
          type: dict

           keys  A list of dicts providing detailed information on the
                 keys.
          elements: dict
          returned: always
          type: list

   msg     Message as to what action was taken.
        returned: always
        type: str

