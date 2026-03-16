> MODULE [1mcommunity.general.scaleway_security_group_rule[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_security_group_rule.py)

  This module manages Security Group Rule on Scaleway account
  https://developer.scaleway.com.

[1mOPTIONS[0m (red indicates it is required):

   [1maction[0m  Rule action.
        choices: [accept, drop]
        type: str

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

   [1mdirection[0m  Rule direction.
        choices: [inbound, outbound]
        type: str

   ip_range  IPV4 CIDR notation to apply to the rule.
        default: 0.0.0.0/0
        type: str

   [1mport[0m    Port related to the rule, null value for all the ports.
        type: int

   [1mprotocol[0m  Network protocol to use.
        choices: [TCP, UDP, ICMP]
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mregion[0m  Scaleway region to use (for example `par1').
        choices: [ams1, EMEA-NL-EVS, par1, EMEA-FR-PAR1, par2, EMEA-FR-PAR2, waw1, EMEA-PL-WAW1]
        type: str

   [1msecurity_group[0m  Security Group unique identifier.
        type: str

   state   Indicate desired state of the Security Group Rule.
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

[1mAUTHOR[0m: Antoine Barbare (@abarbare)

[1mEXAMPLES:[0m
- name: Create a Security Group Rule
  community.general.scaleway_security_group_rule:
    state: present
    region: par1
    protocol: TCP
    port: 80
    ip_range: 0.0.0.0/0
    direction: inbound
    action: accept
    security_group: b57210ee-1281-4820-a6db-329f78596ecb
  register: security_group_rule_creation_task

[1mRETURN VALUES:[0m

   data    This is only present when `state=present'.
        returned: when `state=present'
        sample:
          scaleway_security_group_rule:
            action: accept
            dest_port_from: 80
            dest_port_to: null
            direction: inbound
            editable: null
            id: 10cb0b9a-80f6-4830-abd7-a31cd828b5e9
            ip_range: 0.0.0.0/0
            position: 2
            protocol: TCP
        type: dict

