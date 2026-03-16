> MODULE [1mcommunity.general.clc_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_group.py)

  Create or delete Server Groups at Centurylink Centurylink Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   description  A description of the Server Group.
        default: null
        type: str

   location  Datacenter to create the group in. If location is not
             provided, the group gets created in the default
             datacenter associated with the account.
        default: null
        type: str

   [1mname[0m    The name of the Server Group.
        type: str

   parent  The parent group of the server group. If parent is not
           provided, it creates the group at top level.
        default: null
        type: str

   state   Whether to create or delete the group.
        choices: [present, absent]
        default: present
        type: str

   wait    Whether to wait for the tasks to finish before returning.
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
# Create a Server Group
- name: Create Server Group
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Create / Verify a Server Group at CenturyLink Cloud
      community.general.clc_group:
        name: My Cool Server Group
        parent: Default Group
        state: present
      register: clc

    - name: Debug
      ansible.builtin.debug:
        var: clc

# Delete a Server Group
- name: Delete Server Group
  hosts: localhost
  gather_facts: false
  connection: local
  tasks:
    - name: Delete / Verify Absent a Server Group at CenturyLink Cloud
      community.general.clc_group:
        name: My Cool Server Group
        parent: Default Group
        state: absent
      register: clc

    - name: Debug
      ansible.builtin.debug:
        var: clc

[1mRETURN VALUES:[0m

   group   The group information.
        returned: success
        sample:
          changeInfo:
            createdBy: service.wfad
            createdDate: '2015-07-29T18:52:47Z'
            modifiedBy: service.wfad
            modifiedDate: '2015-07-29T18:52:47Z'
          customFields: []
          description: test group
          groups: []
          id: bb5f12a3c6044ae4ad0a03e73ae12cd1
          links:
          - href: /v2/groups/wfad
            rel: createGroup
            verbs:
            - POST
          - href: /v2/servers/wfad
            rel: createServer
            verbs:
            - POST
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1
            rel: self
            verbs:
            - GET
            - PATCH
            - DELETE
          - href: /v2/groups/wfad/086ac1dfe0b6411989e8d1b77c4065f0
            id: 086ac1dfe0b6411989e8d1b77c4065f0
            rel: parentGroup
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1/defaults
            rel: defaults
            verbs:
            - GET
            - POST
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1/billing
            rel: billing
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1/archive
            rel: archiveGroupAction
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1/statistics
            rel: statistics
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1/upcomingScheduledActivities
            rel: upcomingScheduledActivities
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1/horizontalAutoscalePolicy
            rel: horizontalAutoscalePolicyMapping
            verbs:
            - GET
            - PUT
            - DELETE
          - href: /v2/groups/wfad/bb5f12a3c6044ae4ad0a03e73ae12cd1/scheduledActivities
            rel: scheduledActivities
            verbs:
            - GET
            - POST
          locationId: UC1
          name: test group
          status: active
          type: default
        type: dict

