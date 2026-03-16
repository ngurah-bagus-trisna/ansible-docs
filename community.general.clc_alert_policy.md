> MODULE [1mcommunity.general.clc_alert_policy[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_alert_policy.py)

  An Ansible module to Create or Delete Alert Policies at CenturyLink
  Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   alert_recipients  A list of recipient email IDs to notify the
                     alert. This is required for `state=present'.
        default: null
        elements: str
        type: list

   [1malias[0m   The alias of your CLC Account.
        type: str

   duration  The length of time in minutes that the condition must
             exceed the threshold. This is required for
             `state=present'.
        default: null
        type: str

   id      The alert policy ID. This is mutually exclusive with
           `name'.
        default: null
        type: str

   metric  The metric on which to measure the condition that will
           trigger the alert. This is required for `state=present'.
        choices: [cpu, memory, disk]
        default: null
        type: str

   name    The name of the alert policy. This is mutually exclusive
           with `id'.
        default: null
        type: str

   state   Whether to create or delete the policy.
        choices: [present, absent]
        default: present
        type: str

   threshold  The threshold that will trigger the alert when the
              metric equals or exceeds it. This is required for
              `state=present'. This number represents a percentage and
              must be a value between 5.0 - 95.0 that is a multiple of
              5.0.
        default: null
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
- name: Create Alert Policy Example
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Create an Alert Policy for disk above 80% for 5 minutes
      community.general.clc_alert_policy:
        alias: wfad
        name: 'alert for disk > 80%'
        alert_recipients:
          - test1@centurylink.com
          - test2@centurylink.com
        metric: 'disk'
        duration: '00:05:00'
        threshold: 80
        state: present
      register: policy

    - name: Debug
      ansible.builtin.debug: var=policy

- name: Delete Alert Policy Example
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Delete an Alert Policy
      community.general.clc_alert_policy:
        alias: wfad
        name: 'alert for disk > 80%'
        state: absent
      register: policy

    - name: Debug
      ansible.builtin.debug: var=policy

[1mRETURN VALUES:[0m

   policy  The alert policy information.
        returned: success
        sample:
          actions:
          - action: email
            settings:
              recipients:
              - user1@domain.com
              - user1@domain.com
          id: ba54ac54a60d4a4f1ed6d48c1ce240a7
          links:
          - href: /v2/alertPolicies/alias/ba54ac54a60d4a4fb1d6d48c1ce240a7
            rel: self
            verbs:
            - GET
            - DELETE
            - PUT
          name: test_alert
          triggers:
          - duration: 00:05:00
            metric: disk
            threshold: 80.0
        type: dict

