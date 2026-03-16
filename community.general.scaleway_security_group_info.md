> MODULE [1mcommunity.general.scaleway_security_group_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_security_group_info.py)

  Gather information about the Scaleway security groups available.

[1mOPTIONS[0m (red indicates it is required):

   api_timeout  HTTP timeout to Scaleway API in seconds.
        aliases: [timeout]
        default: 30
        type: int

   [1mapi_token[0m  Scaleway OAuth token.
        aliases: [oauth_token]
        type: str

   api_url  Scaleway API URL.
        aliases: [base_url]
        default: https://api.scaleway.com
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `par1').
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
        type: str

   validate_certs  Validate SSL certs of the Scaleway API.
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

[1mNOTES:[0m
      * Also see the API documentation on
        https://developer.scaleway.com/.
      * If `api_token' is not set within the module, the
        following environment variables can be used in
        decreasing order of precedence `SCW_TOKEN',
        `SCW_API_KEY', `SCW_OAUTH_TOKEN' or `SCW_API_TOKEN'.
      * If one wants to use a different `api_url' one can also
        set the `SCW_API_URL' environment variable.

[1mAUTHOR[0m: Yanis Guenane (@Spredzy), Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: Gather Scaleway security groups information
  community.general.scaleway_security_group_info:
    region: par1
  register: result

- ansible.builtin.debug:
    msg: "{{ result.scaleway_security_group_info }}"

[1mRETURN VALUES:[0m

   scaleway_security_group_info  Response from Scaleway API.
                                 For more details please refer to:
                                 https://developers.scaleway.com/en/products/instance/api/.
        elements: dict
        returned: success
        sample:
          scaleway_security_group_info:
          - description: test-ams
            enable_default_security: true
            id: 7fcde327-8bed-43a6-95c4-6dfbc56d8b51
            name: test-ams
            organization: 3f709602-5e6c-4619-b80c-e841c89734af
            organization_default: false
            servers:
            - id: 12f19bc7-108c-4517-954c-e6b3d0311363
              name: scw-e0d158
        type: list

