> MODULE [1mcommunity.general.pritunl_org_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pritunl_org_info.py)

  A module to list Pritunl organizations using the Pritunl API.

[1mOPTIONS[0m (red indicates it is required):

   organization  Name of the Pritunl organization to search for. If
                 none provided, the module will return all Pritunl
                 organizations.
        aliases: [org]
        default: null
        type: str

   [1mpritunl_api_secret[0m  API Secret found in Administrators > USERNAME >
                       API Secret.
        type: str

   [1mpritunl_api_token[0m  API Token of a Pritunl admin user.
                      It needs to be enabled in Administrators >
                      USERNAME > Enable Token Authentication.
        type: str

   [1mpritunl_url[0m  URL and port of the Pritunl server on which the API is
                enabled.
        type: str

   validate_certs  If certificates should be validated or not.
                   This should never be set to `false', except if you
                   are very sure that your connection to the server
                   can not be subject to a Man In The Middle attack.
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

[1mAUTHOR[0m: Florian Dambrine (@Lowess)

[1mEXAMPLES:[0m
- name: List all existing Pritunl organizations
  community.general.pritunl_org_info:

- name: Search for an organization named MyOrg
  community.general.pritunl_user_info:
    organization: MyOrg

[1mRETURN VALUES:[0m

   organizations  List of Pritunl organizations.
        elements: dict
        returned: success
        sample: [{auth_api: false, auth_secret: null, auth_token: null, id: csftwlu6uhralzi2dpmhekz3,
            name: FooOrg, user_count: 0}, {auth_api: false, auth_secret: null, auth_token: null,
            id: 58070daee63f3b2e6e472c36, name: MyOrg, user_count: 3}, {auth_api: false, auth_secret: null,
            auth_token: null, id: v1sncsxxybnsylc8gpqg85pg, name: BarOrg, user_count: 0}]
        type: list

