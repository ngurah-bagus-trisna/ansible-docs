> MODULE [1mcommunity.general.keycloak_realm_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keycloak_realm_info.py)

  This module allows you to get Keycloak realm public information
  using the Keycloak REST API.
  The names of module options are snake_cased versions of the
  camelCase ones found in the Keycloak API and its documentation at
  https://www.keycloak.org/docs-api/8.0/rest-api/index.html.
  Attributes are multi-valued in the Keycloak API. All attributes are
  lists of individual values and will be returned that way by this
  module. You may pass single values for attributes when calling the
  module, and this will be translated into a list suitable for the
  API.

[1mOPTIONS[0m (red indicates it is required):

   [1mauth_keycloak_url[0m  URL to the Keycloak instance.
        aliases: [url]
        type: str

   realm   They Keycloak realm ID.
        default: master
        type: str

   validate_certs  Verify TLS certificates (do not disable this in
                   production).
        default: true
        type: bool

[1mATTRIBUTES:[0m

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

[1mAUTHOR[0m: Fynn Chen (@fynncfchen)

[1mEXAMPLES:[0m
- name: Get a Keycloak public key
  community.general.keycloak_realm_info:
    realm: MyCustomRealm
    auth_keycloak_url: https://auth.example.com/auth
  delegate_to: localhost

[1mRETURN VALUES:[0m

   msg     Message as to what action was taken.
        returned: always
        type: str

   realm_info  Representation of the realm public information.
        returned: always
        type: dict
        contains:

           account-service  Account console URL.
          returned: always
          sample: https://auth.example.com/auth/realms/MyRealm/account
          type: str

           public_key  Public key of the realm.
          returned: always
          sample: MIIBIjANBgkqhkiG9w0BAQEFAAO...
          type: str

           realm  Realm ID.
          returned: always
          sample: MyRealm
          type: str

           token-service  Token endpoint URL.
          returned: always
          sample: https://auth.example.com/auth/realms/MyRealm/protocol/openid-connect
          type: str

           tokens-not-before  The token not before.
          returned: always
          sample: 0
          type: int

