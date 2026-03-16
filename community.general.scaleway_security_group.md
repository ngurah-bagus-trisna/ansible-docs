> MODULE [1mcommunity.general.scaleway_security_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_security_group.py)

  This module manages Security Group on Scaleway account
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

   description  Description of the Security Group.
        default: null
        type: str

   inbound_default_policy  Default policy for incoming traffic.
        choices: [accept, drop]
        default: null
        type: str

   [1mname[0m    Name of the Security Group.
        type: str

   [1morganization[0m  Organization identifier.
        type: str

   organization_default  Create security group to be the default one.
        default: null
        type: bool

   outbound_default_policy  Default policy for outcoming traffic.
        choices: [accept, drop]
        default: null
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `par1').
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
        type: str

   state   Indicate desired state of the Security Group.
        choices: [absent, present]
        default: present
        type: str

   [1mstateful[0m  Create a stateful security group which allows established
             connections in and out.
        type: bool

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

[1mAUTHOR[0m: Antoine Barbare (@abarbare)

[1mEXAMPLES:[0m
- name: Create a Security Group
  community.general.scaleway_security_group:
    state: present
    region: par1
    name: security_group
    description: "my security group description"
    organization: "43a3b6c8-916f-477b-b7ec-ff1898f5fdd9"
    stateful: false
    inbound_default_policy: accept
    outbound_default_policy: accept
    organization_default: false
  register: security_group_creation_task

[1mRETURN VALUES:[0m

   data    This is only present when `state=present'.
        returned: when `state=present'
        sample:
          scaleway_security_group:
            description: my security group description
            enable_default_security: true
            id: 0168fb1f-cc46-4f69-b4be-c95d2a19bcae
            inbound_default_policy: accept
            name: security_group
            organization: 43a3b6c8-916f-477b-b7ec-ff1898f5fdd9
            organization_default: false
            outbound_default_policy: accept
            servers: []
            stateful: false
        type: dict

