> MODULE [1mcommunity.general.scaleway_image_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_image_info.py)

  Gather information about the Scaleway images available.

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

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway compute zone.
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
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

[1mAUTHOR[0m: Yanis Guenane (@Spredzy), Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: Gather Scaleway images information
  community.general.scaleway_image_info:
    region: par1
  register: result

- ansible.builtin.debug:
    msg: "{{ result.scaleway_image_info }}"

[1mRETURN VALUES:[0m

   scaleway_image_info  Response from Scaleway API.
                        For more details please refer to:
                        https://developers.scaleway.com/en/products/instance/api/.
        elements: dict
        returned: success
        sample:
          scaleway_image_info:
          - arch: x86_64
            creation_date: '2018-07-17T16:18:49.276456+00:00'
            default_bootscript:
              architecture: x86_64
              bootcmdargs: LINUX_COMMON scaleway boot=local nbd.max_part=16
              default: false
              dtb: ''
              id: 15fbd2f7-a0f9-412b-8502-6a44da8d98b8
              initrd: http://169.254.42.24/initrd/initrd-Linux-x86_64-v3.14.5.gz
              kernel: http://169.254.42.24/kernel/x86_64-mainline-lts-4.9-4.9.93-rev1/vmlinuz-4.9.93
              organization: 11111111-1111-4111-8111-111111111111
              public: true
              title: x86_64 mainline 4.9.93 rev1
            extra_volumes: []
            from_server: null
            id: 00ae4a88-3252-4eda-9feb-5f6b56bf5ef0
            modification_date: '2018-07-17T16:42:06.319315+00:00'
            name: Debian Stretch
            organization: 51b656e3-4865-41e8-adbc-0c45bdd780db
            public: true
            root_volume:
              id: da32dfbb-c5ff-476d-ae2d-c297dd09b7dd
              name: snapshot-2a7229dc-d431-4dc5-b66e-95db08b773af-2018-07-17_16:18
              size: 25000000000
              volume_type: l_ssd
            state: available
        type: list

