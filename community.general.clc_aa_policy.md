> MODULE [1mcommunity.general.clc_aa_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_aa_policy.py)

  An Ansible module to Create or Delete Anti-Affinity Policies at
  CenturyLink Cloud.

[1mOPTIONS[0m (red indicates it is required):

   [1mlocation[0m  Datacenter in which the policy lives/should live.
        type: str

   [1mname[0m    The name of the Anti-Affinity Policy.
        type: str

   state   Whether to create or delete the policy.
        choices: [present, absent]
        default: present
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
- name: Create AA Policy
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Create an Anti Affinity Policy
      community.general.clc_aa_policy:
        name: Hammer Time
        location: UK3
        state: present
      register: policy

    - name: Debug
      ansible.builtin.debug:
        var: policy

- name: Delete AA Policy
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Delete an Anti Affinity Policy
      community.general.clc_aa_policy:
        name: Hammer Time
        location: UK3
        state: absent
      register: policy

    - name: Debug
      ansible.builtin.debug:
        var: policy

[1mRETURN VALUES:[0m

   policy  The anti-affinity policy information.
        returned: success
        sample:
          id: 1a28dd0988984d87b9cd61fa8da15424
          links:
          - href: /v2/antiAffinityPolicies/wfad/1a28dd0988984d87b9cd61fa8da15424
            rel: self
            verbs:
            - GET
            - DELETE
            - PUT
          - href: /v2/datacenters/wfad/UC1
            id: uc1
            name: UC1 - US West (Santa Clara)
            rel: location
          location: UC1
          name: test_aa_policy
        type: dict

