> MODULE [1mcommunity.general.clc_server[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_server.py)

  An Ansible module to Create, Delete, Start and Stop servers in
  CenturyLink Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   add_public_ip  Whether to add a public IP to the server.
        default: false
        type: bool

   additional_disks  The list of additional disks for the server.
        default: []
        elements: dict
        type: list

   alert_policy_id  The alert policy to assign to the server. This is
                    mutually exclusive with `alert_policy_name'.
        default: null
        type: str

   alert_policy_name  The alert policy to assign to the server. This
                      is mutually exclusive with `alert_policy_id'.
        default: null
        type: str

   alias   The account alias to provision the servers under.
        default: null
        type: str

   anti_affinity_policy_id  The anti-affinity policy to assign to the
                            server. This is mutually exclusive with
                            `anti_affinity_policy_name'.
        default: null
        type: str

   anti_affinity_policy_name  The anti-affinity policy to assign to
                              the server. This is mutually exclusive
                              with `anti_affinity_policy_id'.
        default: null
        type: str

   configuration_id  Only required for bare metal servers. Specifies
                     the identifier for the specific configuration
                     type of bare metal server to deploy.
        default: null
        type: str

   count   The number of servers to build (mutually exclusive with
           `exact_count').
        default: 1
        type: int

   count_group  Required when exact_count is specified. The Server
                Group use to determine how many servers to deploy.
        default: null
        type: str

   cpu     How many CPUs to provision on the server.
        default: 1
        type: int

   cpu_autoscale_policy_id  The autoscale policy to assign to the
                            server.
        default: null
        type: str

   custom_fields  The list of custom fields to set on the server.
        default: []
        elements: dict
        type: list

   description  The description to set for the server.
        default: null
        type: str

   exact_count  Run in idempotent mode. Will insure that this exact
                number of servers are running in the provided group,
                creating and deleting them to reach that count.
                Requires `count_group' to be set.
        default: null
        type: int

   group   The Server Group to create servers under.
        default: Default Group
        type: str

   ip_address  The IP Address for the server. One is assigned if not
               provided.
        default: null
        type: str

   location  The Datacenter to create servers in.
        default: null
        type: str

   managed_os  Whether to create the server as 'Managed' or not.
        default: false
        type: bool

   memory  Memory in GB.
        default: 1
        type: int

   name    A 1 to 6 character identifier to use for the server. This
           is required when `state=present'.
        default: null
        type: str

   network_id  The network UUID on which to create servers.
        default: null
        type: str

   os_type  Only required for bare metal servers. Specifies the OS to
            provision with the bare metal server.
        choices: [redHat6_64Bit, centOS6_64Bit, windows2012R2Standard_64Bit, ubuntu14_64Bit]
        default: null
        type: str

   packages  The list of blue print packages to run on the server
             after its created.
        default: []
        elements: dict
        type: list

   password  Password for the administrator / root user.
        default: null
        type: str

   primary_dns  Primary DNS used by the server.
        default: null
        type: str

   public_ip_ports  A list of ports to allow on the firewall to the
                    servers public IP, if `add_public_ip=true'.
        default: []
        elements: dict
        type: list

   public_ip_protocol  The protocol to use for the public IP if
                       `add_public_ip=true'.
        choices: [TCP, UDP, ICMP]
        default: TCP
        type: str

   secondary_dns  Secondary DNS used by the server.
        default: null
        type: str

   server_ids  Required for started, stopped, and absent states. A
               list of server IDs to ensure are started, stopped, or
               absent.
        default: []
        elements: str
        type: list

   source_server_password  The password for the source server if a
                           clone is specified.
        default: null
        type: str

   state   The state to insure that the provided resources are in.
        choices: [present, absent, started, stopped]
        default: present
        type: str

   storage_type  The type of storage to attach to the server.
        choices: [standard, hyperscale]
        default: standard
        type: str

   template  The template to use for server creation. Will search for
             a template if a partial string is provided. This is
             required when `state=present'.
        default: null
        type: str

   ttl     The time to live for the server in seconds. The server will
           be deleted when this time expires.
        default: null
        type: str

   type    The type of server to create.
        choices: [standard, hyperscale, bareMetal]
        default: standard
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

- name: Provision a single Ubuntu Server
  community.general.clc_server:
    name: test
    template: ubuntu-14-64
    count: 1
    group: Default Group
    state: present

- name: Ensure 'Default Group' has exactly 5 servers
  community.general.clc_server:
    name: test
    template: ubuntu-14-64
    exact_count: 5
    count_group: Default Group
    group: Default Group

- name: Stop a Server
  community.general.clc_server:
    server_ids:
      - UC1ACCT-TEST01
    state: stopped

- name: Start a Server
  community.general.clc_server:
    server_ids:
      - UC1ACCT-TEST01
    state: started

- name: Delete a Server
  community.general.clc_server:
    server_ids:
      - UC1ACCT-TEST01
    state: absent

[1mRETURN VALUES:[0m

   partially_created_server_ids  The list of server IDs that are
                                 partially created.
        returned: success
        sample: [UC1TEST-SVR01, UC1TEST-SVR02]
        type: list

   server_ids  The list of server IDs that are created.
        returned: success
        sample: [UC1TEST-SVR01, UC1TEST-SVR02]
        type: list

   servers  The list of server objects returned from CLC.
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

