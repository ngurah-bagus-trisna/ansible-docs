> MODULE [1mcommunity.general.clc_firewall_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_firewall_policy.py)

  Create or delete or update firewall policies on Centurylink Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   destination  The list of destination addresses for traffic on the
                terminating firewall. This is required when
                `state=present'.
        default: null
        elements: str
        type: list

   destination_account_alias  CLC alias for the destination account.
        default: null
        type: str

   enabled  Whether the firewall policy is enabled or disabled.
        choices: ['True', 'False']
        default: 'True'
        type: str

   firewall_policy_id  ID of the firewall policy. This is required to
                       update or delete an existing firewall policy.
        default: null
        type: str

   [1mlocation[0m  Target datacenter for the firewall policy.
        type: str

   ports   The list of ports associated with the policy. TCP and UDP
           can take in single ports or port ranges.
           Example: `['any', 'icmp', 'TCP/123', 'UDP/123',
           'TCP/123-456', 'UDP/123-456']'.
        default: null
        elements: str
        type: list

   source  The list of source addresses for traffic on the originating
           firewall. This is required when `state=present'.
        default: null
        elements: str
        type: list

   [1msource_account_alias[0m  CLC alias for the source account.
        type: str

   state   Whether to create or delete the firewall policy.
        choices: [present, absent]
        default: present
        type: str

   wait    Whether to wait for the provisioning tasks to finish before
           returning.
        default: 'True'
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
      * To use this module, it is required to set the below
        environment variables which enables access to the
        Centurylink Cloud.
      * `CLC_V2_API_USERNAME', the account login ID for the
        Centurylink Cloud.
      * `CLC_V2_API_PASSWORD', the account password for the
        Centurylink Cloud.
      * Alternatively, the module accepts the API token and
        account alias. The API token can be generated using the
        CLC account login and password using the HTTP API call @
        https://api.ctl.io/v2/authentication/login.
      * `CLC_V2_API_TOKEN', the API token generated from
        https://api.ctl.io/v2/authentication/login.
      * `CLC_ACCT_ALIAS', the account alias associated with the
        Centurylink Cloud.
      * Users can set `CLC_V2_API_URL' to specify an endpoint
        for pointing to a different CLC environment.

[1mREQUIREMENTS:[0m  requests >= 2.5.0, clc-sdk


[1mAUTHOR[0m: CLC Runner (@clc-runner)

[1mEXAMPLES:[0m
- name: Create Firewall Policy
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Create / Verify an Firewall Policy at CenturyLink Cloud
      clc_firewall:
        source_account_alias: WFAD
        location: VA1
        state: present
        source: 10.128.216.0/24
        destination: 10.128.216.0/24
        ports: Any
        destination_account_alias: WFAD

- name: Delete Firewall Policy
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Delete an Firewall Policy at CenturyLink Cloud
      clc_firewall:
        source_account_alias: WFAD
        location: VA1
        state: absent
        firewall_policy_id: c62105233d7a4231bd2e91b9c791e43e1

[1mRETURN VALUES:[0m

   firewall_policy  The firewall policy information.
        returned: success
        sample:
          destination:
          - 10.1.1.0/24
          - 10.2.2.0/24
          destinationAccount: wfad
          enabled: true
          id: fc36f1bfd47242e488a9c44346438c05
          links:
          - href: http://api.ctl.io/v2-experimental/firewallPolicies/wfad/uc1/fc36f1bfd47242e488a9c44346438c05
            rel: self
            verbs:
            - GET
            - PUT
            - DELETE
          ports:
          - any
          source:
          - 10.1.1.0/24
          - 10.2.2.0/24
          status: active
        type: dict

   firewall_policy_id  The firewall policy ID.
        returned: success
        sample: fc36f1bfd47242e488a9c44346438c05
        type: str

