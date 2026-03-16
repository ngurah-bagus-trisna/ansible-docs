> MODULE [1mcommunity.general.scaleway_container_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_container_info.py)

  This module return information about a container on Scaleway
  account.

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

   [1mname[0m    Name of the container.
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
- name: Get a container info
  community.general.scaleway_container_info:
    namespace_id: '{{ scw_container_namespace }}'
    region: fr-par
    name: my-awesome-container
  register: container_info_task

[1mRETURN VALUES:[0m

   container  The container information.
        returned: always
        sample:
          cpu_limit: 140
          description: Container used for testing scaleway_container ansible module
          domain_name: cnansibletestgfogtjod-cn-ansible-test.functions.fnc.fr-par.scw.cloud
          environment_variables:
            MY_VAR: my_value
          error_message: null
          http_option: ''
          id: c9070eb0-d7a4-48dd-9af3-4fb139890721
          max_concurrency: 50
          max_scale: 5
          memory_limit: 256
          min_scale: 0
          name: cn-ansible-test
          namespace_id: 75e299f1-d1e5-4e6b-bc6e-4fb51cfe1e69
          port: 80
          privacy: public
          protocol: http1
          region: fr-par
          registry_image: rg.fr-par.scw.cloud/namespace-ansible-ci/nginx:latest
          secret_environment_variables:
          - key: MY_SECRET_VAR
            value: $argon2id$v=19$m=65536,t=1,p=2$tb6UwSPWx/rH5Vyxt9Ujfw$5ZlvaIjWwNDPxD9Rdght3NarJz4IETKjpvAU3mMSmFg
          status: created
          timeout: 300s
        type: dict

