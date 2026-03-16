> MODULE [1mcommunity.general.clc_server_snapshot[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_server_snapshot.py)

  An Ansible module to Create, Delete and Restore server snapshots in
  CenturyLink Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   expiration_days  The number of days to keep the server snapshot
                    before it expires.
        default: 7
        type: int

   [1mserver_ids[0m  The list of CLC server IDs.
        elements: str
        type: list

   state   The state to insure that the provided resources are in.
        choices: [present, absent, restore]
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
# Note - You must set the CLC_V2_API_USERNAME And CLC_V2_API_PASSWD Environment variables before running these examples

- name: Create server snapshot
  community.general.clc_server_snapshot:
    server_ids:
      - UC1TEST-SVR01
      - UC1TEST-SVR02
    expiration_days: 10
    wait: true
    state: present

- name: Restore server snapshot
  community.general.clc_server_snapshot:
    server_ids:
      - UC1TEST-SVR01
      - UC1TEST-SVR02
    wait: true
    state: restore

- name: Delete server snapshot
  community.general.clc_server_snapshot:
    server_ids:
      - UC1TEST-SVR01
      - UC1TEST-SVR02
    wait: true
    state: absent

[1mRETURN VALUES:[0m

   server_ids  The list of server IDs that are changed.
        returned: success
        sample: [UC1TEST-SVR01, UC1TEST-SVR02]
        type: list

