> MODULE [1mcommunity.general.scaleway_function[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_function.py)

  This module manages function on Scaleway account.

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

   description  Description of the function.
        default: ''
        type: str

   environment_variables  Environment variables of the function.
                          Injected in function at runtime.
        default: {}
        type: dict

   function_timeout  The length of time your handler can spend
                     processing a request before being stopped.
        default: null
        type: str

   handler  The `module-name.export' value in your function.
        default: null
        type: str

   max_scale  Maximum number of replicas for the function.
        default: null
        type: int

   memory_limit  Resources define performance characteristics of your
                 function.
                 They are allocated to your function at runtime.
        default: null
        type: int

   min_scale  Minimum number of replicas for the function.
        default: null
        type: int

   [1mname[0m    Name of the function.
        type: str

   [1mnamespace_id[0m  Function namespace identifier.
        type: str

   privacy  Privacy policies define whether a function can be executed
            anonymously.
            Choose `public' to enable anonymous execution, or
            `private' to protect your function with an authentication
            mechanism provided by the Scaleway API.
        choices: [public, private]
        default: public
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   redeploy  Redeploy the function if update is required.
        default: false
        type: bool

   [1mregion[0m  Scaleway region to use (for example `fr-par').
        choices: [fr-par, nl-ams, pl-waw]
        type: str

   [1mruntime[0m  Runtime of the function.
            See
            https://www.scaleway.com/en/docs/compute/functions/reference-content/functions-lifecycle/
            for all available runtimes.
        type: str

   secret_environment_variables  Secret environment variables of the
                                 function.
                                 Updating those values will not output
                                 a `changed' state in Ansible.
                                 Injected in function at runtime.
        default: {}
        type: dict

   state   Indicate desired state of the function.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  Validate SSL certs of the Scaleway API.
        default: true
        type: bool

   wait    Wait for the resource to reach its desired state before
           returning.
        default: true
        type: bool

   wait_sleep_time  Time to wait before every attempt to check the
                    state of the resource.
        default: 3
        type: int

   wait_timeout  Time to wait for the resource to reach the expected
                 state.
        default: 300
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Also see the API documentation on
        https://developer.scaleway.com/.
      * If `api_token' is not set within the module, the
        following environment variables can be used in
        decreasing order of precedence `SCW_TOKEN',
        `SCW_API_KEY', `SCW_OAUTH_TOKEN' or `SCW_API_TOKEN'.
      * If one wants to use a different `api_url' one can also
        set the `SCW_API_URL' environment variable.

[1mREQUIREMENTS:[0m  passlib[argon2] >= 1.7.4


[1mAUTHOR[0m: Guillaume MARTINEZ (@Lunik)

[1mEXAMPLES:[0m
- name: Create a function
  community.general.scaleway_function:
    namespace_id: '{{ scw_function_namespace }}'
    region: fr-par
    state: present
    name: my-awesome-function
    runtime: python3
    environment_variables:
      MY_VAR: my_value
    secret_environment_variables:
      MY_SECRET_VAR: my_secret_value
  register: function_creation_task

- name: Make sure function is deleted
  community.general.scaleway_function:
    namespace_id: '{{ scw_function_namespace }}'
    region: fr-par
    state: absent
    name: my-awesome-function

[1mRETURN VALUES:[0m

   function  The function information.
        returned: when `state=present'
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

