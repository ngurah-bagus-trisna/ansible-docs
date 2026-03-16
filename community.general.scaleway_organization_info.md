> MODULE [1mcommunity.general.scaleway_organization_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_organization_info.py)

  Gather information about the Scaleway organizations available.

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
        default: https://account.scaleway.com
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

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
- name: Gather Scaleway organizations information
  community.general.scaleway_organization_info:
  register: result

- ansible.builtin.debug:
    msg: "{{ result.scaleway_organization_info }}"

[1mRETURN VALUES:[0m

   scaleway_organization_info  Response from Scaleway API.
        elements: dict
        returned: success
        sample:
          scaleway_organization_info:
          - address_city_name: Paris
            address_country_code: FR
            address_line1: 42 Rue de l'univers
            address_line2: null
            address_postal_code: '75042'
            address_subdivision_code: FR-75
            creation_date: '2018-08-06T13:43:28.508575+00:00'
            currency: EUR
            customer_class: individual
            id: 3f709602-5e6c-4619-b80c-e8432ferewtr
            locale: fr_FR
            modification_date: '2018-08-06T14:56:41.401685+00:00'
            name: James Bond
            support_id: '694324'
            support_level: basic
            support_pin: '9324'
            users: []
            vat_number: null
            warnings: []
        type: list

