> MODULE [1mcommunity.general.scaleway_container[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_container.py)

  This module manages container on Scaleway account.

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

   container_timeout  The length of time your handler can spend
                      processing a request before being stopped.
        default: null
        type: str

   description  Description of the container namespace.
        default: ''
        type: str

   environment_variables  Environment variables of the container
                          namespace.
                          Injected in container at runtime.
        default: {}
        type: dict

   max_concurrency  Maximum number of connections per container.
                    This parameter will be used to trigger
                    autoscaling.
        default: null
        type: int

   max_scale  Maximum number of replicas for the container.
        default: null
        type: int

   memory_limit  Resources define performance characteristics of your
                 container.
                 They are allocated to your container at runtime.
        default: null
        type: int

   min_scale  Minimum number of replicas for the container.
        default: null
        type: int

   [1mname[0m    Name of the container namespace.
        type: str

   [1mnamespace_id[0m  Container namespace identifier.
        type: str

   port    Listen port used to expose the container.
        default: null
        type: int

   privacy  Privacy policies define whether a container can be
            executed anonymously.
            Choose `public' to enable anonymous execution, or
            `private' to protect your container with an authentication
            mechanism provided by the Scaleway API.
        choices: [public, private]
        default: public
        type: str

   protocol  Communication protocol of the container.
        choices: [http1, h2c]
        default: http1
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   redeploy  Redeploy the container if update is required.
        default: false
        type: bool

   [1mregion[0m  Scaleway region to use (for example `fr-par').
        choices: [fr-par, nl-ams, pl-waw]
        type: str

   [1mregistry_image[0m  The name of image used for the container.
        type: str

   secret_environment_variables  Secret environment variables of the
                                 container namespace.
                                 Updating those values will not output
                                 a `changed' state in Ansible.
                                 Injected in container at runtime.
        default: {}
        type: dict

   state   Indicate desired state of the container.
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
- name: Create a container
  community.general.scaleway_container:
    namespace_id: '{{ scw_container_namespace }}'
    state: present
    region: fr-par
    name: my-awesome-container
    registry_image: rg.fr-par.scw.cloud/funcscwtestrgy2f9zw/nginx:latest
    environment_variables:
      MY_VAR: my_value
    secret_environment_variables:
      MY_SECRET_VAR: my_secret_value
  register: container_creation_task

- name: Make sure container is deleted
  community.general.scaleway_container:
    namespace_id: '{{ scw_container_namespace }}'
    state: absent
    region: fr-par
    name: my-awesome-container

[1mRETURN VALUES:[0m

   container  The container information.
        returned: when `state=present'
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

