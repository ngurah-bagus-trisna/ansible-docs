> MODULE [1mcommunity.general.scaleway_lb[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_lb.py)

  This module manages load-balancers on Scaleway.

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

   [1mdescription[0m  Description of the load-balancer.
        type: str

   [1mname[0m    Name of the load-balancer.
        type: str

   [1morganization_id[0m  Organization identifier.
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway zone.
        choices: [nl-ams, fr-par, pl-waw]
        type: str

   state   Indicate desired state of the instance.
        choices: [present, absent]
        default: present
        type: str

   tags    List of tags to apply to the load-balancer.
        default: []
        elements: str
        type: list

   validate_certs  Validate SSL certs of the Scaleway API.
        default: true
        type: bool

   wait    Wait for the load-balancer to reach its desired state
           before returning.
        default: false
        type: bool

   wait_sleep_time  Time to wait before every attempt to check the
                    state of the load-balancer.
        default: 3
        type: int

   wait_timeout  Time to wait for the load-balancer to reach the
                 expected state.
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

[1mAUTHOR[0m: Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: Create a load-balancer
  community.general.scaleway_lb:
    name: foobar
    state: present
    organization_id: 951df375-e094-4d26-97c1-ba548eeb9c42
    region: fr-par
    tags:
      - hello

- name: Delete a load-balancer
  community.general.scaleway_lb:
    name: foobar
    state: absent
    organization_id: 951df375-e094-4d26-97c1-ba548eeb9c42
    region: fr-par

