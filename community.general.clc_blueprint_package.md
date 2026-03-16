> MODULE [1mcommunity.general.clc_blueprint_package[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/clc_blueprint_package.py)

  An Ansible module to deploy blue print package on a set of servers
  in CenturyLink Cloud.
[1mDEPRECATED: [0m
	Reason: Lumen Public Cloud (formerly known as CenturyLink Cloud) has gone End-of-Life in September 2023. See more at U(https://www.ctl.io/knowledge-base/release-notes/2023/lumen-public-cloud-platform-end-of-life-notice/?).

	Will be removed in: community.general 11.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   [1mpackage_id[0m  The package ID of the blue print.
        type: str

   package_params  The dictionary of arguments required to deploy the
                   blue print.
        default: {}
        type: dict

   [1mserver_ids[0m  A list of server IDs to deploy the blue print package.
        elements: str
        type: list

   state   Whether to install or uninstall the package. Currently it
           supports only `present' for install action.
        choices: [present]
        default: present
        type: str

   wait    Whether to wait for the tasks to finish before returning.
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

- name: Deploy package
  community.general.clc_blueprint_package:
    server_ids:
      - UC1TEST-SERVER1
      - UC1TEST-SERVER2
    package_id: 77abb844-579d-478d-3955-c69ab4a7ba1a
    package_params: {}

[1mRETURN VALUES:[0m

   server_ids  The list of server IDs that are changed.
        returned: success
        sample: [UC1TEST-SERVER1, UC1TEST-SERVER2]
        type: list

