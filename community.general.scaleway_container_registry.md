> MODULE [1mcommunity.general.scaleway_container_registry[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_container_registry.py)

  This module manages container registries on Scaleway account.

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

   description  Description of the container registry.
        default: ''
        type: str

   [1mname[0m    Name of the container registry.
        type: str

   privacy_policy  Default visibility policy.
                   Everyone will be able to pull images from a
                   `public' registry.
        choices: [public, private]
        default: private
        type: str

   [1mproject_id[0m  Project identifier.
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `fr-par').
        choices: [fr-par, nl-ams, pl-waw]
        type: str

   state   Indicate desired state of the container registry.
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

[1mAUTHOR[0m: Guillaume MARTINEZ (@Lunik)

[1mEXAMPLES:[0m
- name: Create a container registry
  community.general.scaleway_container_registry:
    project_id: '{{ scw_project }}'
    state: present
    region: fr-par
    name: my-awesome-container-registry
  register: container_registry_creation_task

- name: Make sure container registry is deleted
  community.general.scaleway_container_registry:
    project_id: '{{ scw_project }}'
    state: absent
    region: fr-par
    name: my-awesome-container-registry

[1mRETURN VALUES:[0m

   container_registry  The container registry information.
        returned: when `state=present'
        sample:
          created_at: '2022-10-14T09:51:07.949716Z'
          description: Managed by Ansible
          endpoint: rg.fr-par.scw.cloud/my-awesome-registry
          id: 0d7d5270-7864-49c2-920b-9fd6731f3589
          image_count: 0
          is_public: false
          name: my-awesome-registry
          organization_id: 10697b59-5c34-4d24-8d15-9ff2d3b89f58
          project_id: 3da4f0b2-06be-4773-8ec4-5dfa435381be
          region: fr-par
          size: 0
          status: ready
          status_message: ''
          updated_at: '2022-10-14T09:51:07.949716Z'
        type: dict

