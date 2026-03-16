> MODULE [1mcommunity.general.clc_modify_server[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_modify_server.py)

  An Ansible module to modify servers in CenturyLink Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   alert_policy_id  The alert policy ID to be associated to the
                    server. This is mutually exclusive with
                    `alert_policy_name'.
        default: null
        type: str

   alert_policy_name  The alert policy name to be associated to the
                      server. This is mutually exclusive with
                      `alert_policy_id'.
        default: null
        type: str

   anti_affinity_policy_id  The anti affinity policy ID to be set for
                            a hyper scale server. This is mutually
                            exclusive with
                            `anti_affinity_policy_name'.
        default: null
        type: str

   anti_affinity_policy_name  The anti affinity policy name to be set
                              for a hyper scale server. This is
                              mutually exclusive with
                              `anti_affinity_policy_id'.
        default: null
        type: str

   cpu     How many CPUs to update on the server.
        default: null
        type: str

   memory  Memory (in GB) to set to the server.
        default: null
        type: str

   [1mserver_ids[0m  A list of server IDs to modify.
        elements: str
        type: list

   state   The state to insure that the provided resources are in.
        choices: [present, absent]
        default: present
        type: str

   wait    Whether to wait for the provisioning tasks to finish before
           returning.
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
# Note - You must set the CLC_V2_API_USERNAME And CLC_V2_API_PASSWD Environment variables before running these examples

- name: Set the cpu count to 4 on a server
  community.general.clc_modify_server:
    server_ids:
      - UC1TESTSVR01
      - UC1TESTSVR02
    cpu: 4
    state: present

- name: Set the memory to 8GB on a server
  community.general.clc_modify_server:
    server_ids:
      - UC1TESTSVR01
      - UC1TESTSVR02
    memory: 8
    state: present

- name: Set the anti affinity policy on a server
  community.general.clc_modify_server:
    server_ids:
      - UC1TESTSVR01
      - UC1TESTSVR02
    anti_affinity_policy_name: 'aa_policy'
    state: present

- name: Remove the anti affinity policy on a server
  community.general.clc_modify_server:
    server_ids:
      - UC1TESTSVR01
      - UC1TESTSVR02
    anti_affinity_policy_name: 'aa_policy'
    state: absent

- name: Add the alert policy on a server
  community.general.clc_modify_server:
    server_ids:
      - UC1TESTSVR01
      - UC1TESTSVR02
    alert_policy_name: 'alert_policy'
    state: present

- name: Remove the alert policy on a server
  community.general.clc_modify_server:
    server_ids:
      - UC1TESTSVR01
      - UC1TESTSVR02
    alert_policy_name: 'alert_policy'
    state: absent

- name: Ret the memory to 16GB and cpu to 8 core on a lust if servers
  community.general.clc_modify_server:
    server_ids:
      - UC1TESTSVR01
      - UC1TESTSVR02
    cpu: 8
    memory: 16
    state: present

[1mRETURN VALUES:[0m

   server_ids  The list of server IDs that are changed.
        returned: success
        sample: [UC1TEST-SVR01, UC1TEST-SVR02]
        type: list

   servers  The list of server objects that are changed.
        returned: success
        sample: [{changeInfo: {createdBy: service.wfad, createdDate: 1438196820, modifiedBy: service.wfad,
              modifiedDate: 1438196820}, description: test-server, details: {alertPolicies: [],
              cpu: 1, customFields: [], diskCount: 3, disks: [{id: '0:0', partitionPaths: [],
                  sizeGB: 1}, {id: '0:1', partitionPaths: [], sizeGB: 2}, {id: '0:2', partitionPaths: [],
                  sizeGB: 14}], hostName: '', inMaintenanceMode: false, ipAddresses: [{internal: 10.1.1.1}],
              memoryGB: 1, memoryMB: 1024, partitions: [], powerState: started, snapshots: [],
              storageGB: 17}, groupId: 086ac1dfe0b6411989e8d1b77c4065f0, id: test-server,
            ipaddress: 10.120.45.23, isTemplate: false, links: [{href: /v2/servers/wfad/test-server,
                id: test-server, rel: self, verbs: [GET, PATCH, DELETE]}, {href: /v2/groups/wfad/086ac1dfe0b6411989e8d1b77c4065f0,
                id: 086ac1dfe0b6411989e8d1b77c4065f0, rel: group}, {href: /v2/accounts/wfad,
                id: wfad, rel: account}, {href: /v2/billing/wfad/serverPricing/test-server,
                rel: billing}, {href: /v2/servers/wfad/test-server/publicIPAddresses, rel: publicIPAddresses,
                verbs: [POST]}, {href: /v2/servers/wfad/test-server/credentials, rel: credentials},
              {href: /v2/servers/wfad/test-server/statistics, rel: statistics}, {href: /v2/servers/wfad/510ec21ae82d4dc89d28479753bf736a/upcomingScheduledActivities,
                rel: upcomingScheduledActivities}, {href: /v2/servers/wfad/510ec21ae82d4dc89d28479753bf736a/scheduledActivities,
                rel: scheduledActivities, verbs: [GET, POST]}, {href: /v2/servers/wfad/test-server/capabilities,
                rel: capabilities}, {href: /v2/servers/wfad/test-server/alertPolicies, rel: alertPolicyMappings,
                verbs: [POST]}, {href: /v2/servers/wfad/test-server/antiAffinityPolicy, rel: antiAffinityPolicyMapping,
                verbs: [PUT, DELETE]}, {href: /v2/servers/wfad/test-server/cpuAutoscalePolicy,
                rel: cpuAutoscalePolicyMapping, verbs: [PUT, DELETE]}], locationId: UC1, name: test-server,
            os: ubuntu14_64Bit, osType: Ubuntu 14 64-bit, status: active, storageType: standard,
            type: standard}]
        type: list

