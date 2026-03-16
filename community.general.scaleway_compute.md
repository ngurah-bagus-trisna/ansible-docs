> MODULE [1mcommunity.general.scaleway_compute[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_compute.py)

  This module manages compute instances on Scaleway.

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

   [1mcommercial_type[0m  Commercial name of the compute node.
        type: str

   enable_ipv6  Enable public IPv6 connectivity on the instance.
        default: false
        type: bool

   [1mimage[0m   Image identifier used to start the instance with.
        type: str

   name    Name of the instance.
        default: null
        type: str

   organization  Organization identifier.
                 Exactly one of `project' and `organization' must be
                 specified.
        default: null
        type: str

   project  Project identifier.
            Exactly one of `project' and `organization' must be
            specified.
        default: null
        type: str

   public_ip  Manage public IP on a Scaleway server.
              Could be Scaleway IP address UUID.
              `dynamic' Means that IP is destroyed at the same time
              the host is destroyed.
              `absent' Means no public IP at all.
        default: absent
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway compute zone.
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
        type: str

   security_group  Security group unique identifier.
                   If no value provided, the default security group or
                   current security group will be used.
        default: null
        type: str

   state   Indicate desired state of the instance.
        choices: [present, absent, running, restarted, stopped]
        default: present
        type: str

   tags    List of tags to apply to the instance (5 max).
        default: []
        elements: str
        type: list

   validate_certs  Validate SSL certs of the Scaleway API.
        default: true
        type: bool

   wait    Wait for the instance to reach its desired state before
           returning.
        default: false
        type: bool

   wait_sleep_time  Time to wait before every attempt to check the
                    state of the server.
        default: 3
        type: int

   wait_timeout  Time to wait for the server to reach the expected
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

[1mAUTHOR[0m: Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: Create a server
  community.general.scaleway_compute:
    name: foobar
    state: present
    image: 89ee4018-f8c3-4dc4-a6b5-bca14f985ebe
    project: 951df375-e094-4d26-97c1-ba548eeb9c42
    region: ams1
    commercial_type: VC1S
    tags:
      - test
      - www

- name: Create a server attached to a security group
  community.general.scaleway_compute:
    name: foobar
    state: present
    image: 89ee4018-f8c3-4dc4-a6b5-bca14f985ebe
    project: 951df375-e094-4d26-97c1-ba548eeb9c42
    region: ams1
    commercial_type: VC1S
    security_group: 4a31b633-118e-4900-bd52-facf1085fc8d
    tags:
      - test
      - www

- name: Destroy it right after
  community.general.scaleway_compute:
    name: foobar
    state: absent
    image: 89ee4018-f8c3-4dc4-a6b5-bca14f985ebe
    project: 951df375-e094-4d26-97c1-ba548eeb9c42
    region: ams1
    commercial_type: VC1S

