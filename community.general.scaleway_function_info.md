> MODULE [1mcommunity.general.scaleway_function_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_function_info.py)

  This module return information about a function on Scaleway account.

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

   [1mname[0m    Name of the function.
        type: str

   [1mnamespace_id[0m  Container namespace identifier.
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `fr-par').
        choices: [fr-par, nl-ams, pl-waw]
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

[1mAUTHOR[0m: Guillaume MARTINEZ (@Lunik)

[1mEXAMPLES:[0m
- name: Get a function info
  community.general.scaleway_function_info:
    namespace_id: '{{ scw_function_namespace }}'
    region: fr-par
    name: my-awesome-function
  register: function_info_task

[1mRETURN VALUES:[0m

   function  The function information.
        returned: always
        sample:
          cpu_limit: 140
          description: Function used for testing scaleway_function ansible module
          domain_name: fnansibletestfxamabuc-fn-ansible-test.functions.fnc.fr-par.scw.cloud
          environment_variables:
            MY_VAR: my_value
          error_message: null
          handler: handler.handle
          http_option: ''
          id: ceb64dc4-4464-4196-8e20-ecef705475d3
          max_scale: 5
          memory_limit: 256
          min_scale: 0
          name: fn-ansible-test
          namespace_id: 82737d8d-0ebb-4d89-b0ad-625876eca50d
          privacy: public
          region: fr-par
          runtime: python310
          runtime_message: ''
          secret_environment_variables:
          - key: MY_SECRET_VAR
            value: $argon2id$v=19$m=65536,t=1,p=2$tb6UwSPWx/rH5Vyxt9Ujfw$5ZlvaIjWwNDPxD9Rdght3NarJz4IETKjpvAU3mMSmFg
          status: created
          timeout: 300s
        type: dict

