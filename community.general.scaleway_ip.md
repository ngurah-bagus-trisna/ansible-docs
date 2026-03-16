> MODULE [1mcommunity.general.scaleway_ip[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_ip.py)

  This module manages IP on Scaleway account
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

   id      ID of the Scaleway IP (UUID).
        default: null
        type: str

   [1morganization[0m  Scaleway organization identifier.
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example par1).
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
        type: str

   reverse  Reverse to assign to the IP.
        default: null
        type: str

   server  ID of the server you want to attach an IP to.
           To unattach an IP do not specify this option.
        default: null
        type: str

   state   Indicate desired state of the IP.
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

[1mAUTHOR[0m: Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: Create an IP
  community.general.scaleway_ip:
    organization: '{{ scw_org }}'
    state: present
    region: par1
  register: ip_creation_task

- name: Make sure IP deleted
  community.general.scaleway_ip:
    id: '{{ ip_creation_task.scaleway_ip.id }}'
    state: absent
    region: par1

[1mRETURN VALUES:[0m

   data    This is only present when `state=present'.
        returned: when `state=present'
        sample:
          ips:
          - address: 212.47.232.136
            id: dd9e8df6-6775-4863-b517-e0b0ee3d7477
            organization: 951df375-e094-4d26-97c1-ba548eeb9c42
            reverse: null
            server:
              id: 3f1568ca-b1a2-4e98-b6f7-31a0588157f1
              name: ansible_tuto-1
        type: dict

