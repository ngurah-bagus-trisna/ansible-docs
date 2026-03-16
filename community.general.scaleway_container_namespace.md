> MODULE [1mcommunity.general.scaleway_container_namespace[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_container_namespace.py)

  This module manages container namespaces on Scaleway account.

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

   description  Description of the container namespace.
        default: ''
        type: str

   environment_variables  Environment variables of the container
                          namespace.
                          Injected in containers at runtime.
        default: {}
        type: dict

   [1mname[0m    Name of the container namespace.
        type: str

   [1mproject_id[0m  Project identifier.
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `fr-par').
        choices: [fr-par, nl-ams, pl-waw]
        type: str

   secret_environment_variables  Secret environment variables of the
                                 container namespace.
                                 Updating those values will not output
                                 a `changed' state in Ansible.
                                 Injected in containers at runtime.
        default: {}
        type: dict

   state   Indicate desired state of the container namespace.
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
- name: Create a container namespace
  community.general.scaleway_container_namespace:
    project_id: '{{ scw_project }}'
    state: present
    region: fr-par
    name: my-awesome-container-namespace
    environment_variables:
      MY_VAR: my_value
    secret_environment_variables:
      MY_SECRET_VAR: my_secret_value
  register: container_namespace_creation_task

- name: Make sure container namespace is deleted
  community.general.scaleway_container_namespace:
    project_id: '{{ scw_project }}'
    state: absent
    region: fr-par
    name: my-awesome-container-namespace

[1mRETURN VALUES:[0m

   container_namespace  The container namespace information.
        returned: when `state=present'
        sample:
          description: ''
          environment_variables:
            MY_VAR: my_value
          error_message: null
          id: 531a1fd7-98d2-4a74-ad77-d398324304b8
          name: my-awesome-container-namespace
          organization_id: e04e3bdc-015c-4514-afde-9389e9be24b0
          project_id: d44cea58-dcb7-4c95-bff1-1105acb60a98
          region: fr-par
          registry_endpoint: ''
          registry_namespace_id: ''
          secret_environment_variables:
          - key: MY_SECRET_VAR
            value: $argon2id$v=19$m=65536,t=1,p=2$tb6UwSPWx/rH5Vyxt9Ujfw$5ZlvaIjWwNDPxD9Rdght3NarJz4IETKjpvAU3mMSmFg
          status: pending
        type: dict

