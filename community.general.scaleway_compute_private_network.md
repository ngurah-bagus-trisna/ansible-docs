> MODULE [1mcommunity.general.scaleway_compute_private_network[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_compute_private_network.py)

  This module add or remove a private network to a compute instance
  (https://developer.scaleway.com).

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

   [1mcompute_id[0m  ID of the compute instance (see
               community.general.scaleway_compute).
        type: str

   [1mprivate_network_id[0m  ID of the private network (see
                       community.general.scaleway_private_network).
        type: str

   [1mproject[0m  Project identifier.
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `par1').
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
        type: str

   state   Indicate desired state of the VPC.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  Validate SSL certs of the Scaleway API.
        default: true
        type: bool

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

[1mAUTHOR[0m: Pascal MANGIN (@pastral)

[1mEXAMPLES:[0m
- name: Plug a VM to a private network
  community.general.scaleway_compute_private_network:
    project: '{{ scw_project }}'
    state: present
    region: par1
    compute_id: "12345678-f1e6-40ec-83e5-12345d67ed89"
    private_network_id: "22345678-f1e6-40ec-83e5-12345d67ed89"
  register: nicsvpc_creation_task

- name: Unplug a VM from a private network
  community.general.scaleway_compute_private_network:
    project: '{{ scw_project }}'
    state: absent
    region: par1
    compute_id: "12345678-f1e6-40ec-83e5-12345d67ed89"
    private_network_id: "22345678-f1e6-40ec-83e5-12345d67ed89"

[1mRETURN VALUES:[0m

   scaleway_compute_private_network  Information on the VPC.
        returned: success when `state=present'
        sample:
          created_at: '2022-01-15T11:11:12.676445Z'
          id: 12345678-f1e6-40ec-83e5-12345d67ed89
          name: network
          organization_id: a123b4cd-ef5g-678h-90i1-jk2345678l90
          project_id: a123b4cd-ef5g-678h-90i1-jk2345678l90
          tags:
          - tag1
          - tag2
          - tag3
          - tag4
          - tag5
          updated_at: '2022-01-15T11:12:04.624837Z'
          zone: fr-par-2
        type: dict

