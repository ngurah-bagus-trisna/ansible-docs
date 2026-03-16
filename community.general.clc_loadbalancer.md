> MODULE [1mcommunity.general.clc_loadbalancer[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_loadbalancer.py)

  An Ansible module to Create, Delete shared loadbalancers in
  CenturyLink Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   [1malias[0m   The alias of your CLC Account.
        type: str

   description  A description for the loadbalancer.
        default: null
        type: str

   [1mlocation[0m  The location of the datacenter where the load balancer
             resides in.
        type: str

   method  The balancing method for the load balancer pool.
        choices: [leastConnection, roundRobin]
        default: null
        type: str

   [1mname[0m    The name of the loadbalancer.
        type: str

   nodes   A list of nodes that needs to be added to the load balancer
           pool.
        default: []
        elements: dict
        type: list

   persistence  The persistence method for the load balancer.
        choices: [standard, sticky]
        default: null
        type: str

   port    Port to configure on the public-facing side of the load
           balancer pool.
        choices: ['80', '443']
        default: null
        type: str

   state   Whether to create or delete the load balancer pool.
        choices: [present, absent, port_absent, nodes_present, nodes_absent]
        default: present
        type: str

   status  The status of the loadbalancer.
        choices: [enabled, disabled]
        default: enabled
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
# Note - You must set the CLC_V2_API_USERNAME And CLC_V2_API_PASSWD Environment variables before running these examples
- name: Create Loadbalancer
  hosts: localhost
  connection: local
  tasks:
    - name: Actually Create things
      community.general.clc_loadbalancer:
        name: test
        description: test
        alias: TEST
        location: WA1
        port: 443
        nodes:
          - ipAddress: 10.11.22.123
            privatePort: 80
        state: present

- name: Add node to an existing loadbalancer pool
  hosts: localhost
  connection: local
  tasks:
    - name: Actually Create things
      community.general.clc_loadbalancer:
        name: test
        description: test
        alias: TEST
        location: WA1
        port: 443
        nodes:
          - ipAddress: 10.11.22.234
            privatePort: 80
        state: nodes_present

- name: Remove node from an existing loadbalancer pool
  hosts: localhost
  connection: local
  tasks:
    - name: Actually Create things
      community.general.clc_loadbalancer:
        name: test
        description: test
        alias: TEST
        location: WA1
        port: 443
        nodes:
          - ipAddress: 10.11.22.234
            privatePort: 80
        state: nodes_absent

- name: Delete LoadbalancerPool
  hosts: localhost
  connection: local
  tasks:
    - name: Actually Delete things
      community.general.clc_loadbalancer:
        name: test
        description: test
        alias: TEST
        location: WA1
        port: 443
        nodes:
          - ipAddress: 10.11.22.123
            privatePort: 80
        state: port_absent

- name: Delete Loadbalancer
  hosts: localhost
  connection: local
  tasks:
    - name: Actually Delete things
      community.general.clc_loadbalancer:
        name: test
        description: test
        alias: TEST
        location: WA1
        port: 443
        nodes:
          - ipAddress: 10.11.22.123
            privatePort: 80
        state: absent

[1mRETURN VALUES:[0m

   loadbalancer  The load balancer result object from CLC.
        returned: success
        sample:
          description: test-lb
          id: ab5b18cb81e94ab9925b61d1ca043fb5
          ipAddress: 66.150.174.197
          links:
          - href: /v2/sharedLoadBalancers/wfad/wa1/ab5b18cb81e94ab9925b61d1ca043fb5
            rel: self
            verbs:
            - GET
            - PUT
            - DELETE
          - href: /v2/sharedLoadBalancers/wfad/wa1/ab5b18cb81e94ab9925b61d1ca043fb5/pools
            rel: pools
            verbs:
            - GET
            - POST
          name: test-lb
          pools: []
          status: enabled
        type: dict

