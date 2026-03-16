> MODULE [1mcommunity.general.scaleway_volume[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_volume.py)

  This module manages volumes on Scaleway account
  https://developer.scaleway.com.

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

   [1mname[0m    Name used to identify the volume.
        type: str

   organization  ScaleWay organization ID to which volume belongs.
        default: null
        type: str

   project  Scaleway project ID to which volume belongs.
        default: null
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example par1).
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
        type: str

   size    Size of the volume in bytes.
        default: null
        type: int

   state   Indicate desired state of the volume.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  Validate SSL certs of the Scaleway API.
        default: true
        type: bool

   volume_type  Type of the volume (for example 'l_ssd').
        default: null
        type: str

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

[1mAUTHOR[0m: Henryk Konsek (@hekonsek)

[1mEXAMPLES:[0m
- name: Create 10GB volume
  community.general.scaleway_volume:
    name: my-volume
    state: present
    region: par1
    project: "{{ scw_org }}"
    "size": 10000000000
    volume_type: l_ssd
  register: server_creation_check_task

- name: Make sure volume deleted
  community.general.scaleway_volume:
    name: my-volume
    state: absent
    region: par1

[1mRETURN VALUES:[0m

   data    This is only present when `state=present'.
        returned: when `state=present'
        sample:
          volume:
            export_uri: null
            id: c675f420-cfeb-48ff-ba2a-9d2a4dbe3fcd
            name: volume-0-3
            project: 000a115d-2852-4b0a-9ce8-47f1134ba95a
            server: null
            size: 10000000000
            volume_type: l_ssd
        type: dict

