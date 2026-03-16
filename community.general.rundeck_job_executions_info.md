> MODULE [1mcommunity.general.rundeck_job_executions_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rundeck_job_executions_info.py)

  This module gets the list of executions for a specified Rundeck job.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_token[0m  Rundeck User API Token.
        type: str

   api_version  Rundeck API version to be used.
                API version must be at least 14.
        default: 39
        type: int

   client_cert  PEM formatted certificate chain file to be used for
                SSL client authentication.
                This file can also include the key as well, and if the
                key is included, `client_key' is not required.
        default: null
        type: path

   client_key  PEM formatted file that contains your private key to be
               used for SSL client authentication.
               If `client_cert' contains both the certificate and key,
               this option is not required.
        default: null
        type: path

   force   If `yes' do not get a cached copy.
        default: false
        type: bool

   force_basic_auth  Credentials specified with `url_username' and
                     `url_password' should be passed in HTTP Header.
        default: false
        type: bool

   http_agent  Header to identify as, generally appears in web server
               logs.
        default: ansible-httpget
        type: str

   [1mjob_id[0m  The job unique ID.
        type: str

   max     Max results to return.
        default: 20
        type: int

   offset  The start point to return the results.
        default: 0
        type: int

   status  The job status to filter.
        choices: [succeeded, failed, aborted, running]
        default: null
        type: str

   [1murl[0m     Rundeck instance URL.
        type: str

   url_password  The password for use in HTTP basic authentication.
                 If the `url_username' parameter is not specified, the
                 `url_password' parameter will not be used.
        default: null
        type: str

   url_username  The username for use in HTTP basic authentication.
                 This parameter can be used without `url_password' for
                 sites that allow empty passwords.
        default: null
        type: str

   use_gssapi  Use GSSAPI to perform the authentication, typically
               this is for Kerberos or Kerberos through Negotiate
               authentication.
               Requires the Python library gssapi
               <https://github.com/pythongssapi/python-gssapi> to be
               installed.
               Credentials for GSSAPI can be specified with
               `url_username'/`url_password' or with the GSSAPI env
               var `KRB5CCNAME' that specified a custom Kerberos
               credential cache.
               NTLM authentication is [1mnot[0m supported even if
               the GSSAPI mech for NTLM has been installed.
        default: false
        type: bool

   use_proxy  If `no', it will not use a proxy, even if one is defined
              in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  If `no', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mAUTHOR[0m: Phillipe Smith (@phsmith)

[1mEXAMPLES:[0m
- name: Get Rundeck job executions info
  community.general.rundeck_job_executions_info:
    url: "https://rundeck.example.org"
    api_version: 39
    api_token: "mytoken"
    job_id: "xxxxxxxxxxxxxxxxx"
  register: rundeck_job_executions_info

- name: Show Rundeck job executions info
  ansible.builtin.debug:
    var: rundeck_job_executions_info.executions

[1mRETURN VALUES:[0m

   executions  Job executions list.
        elements: dict
        returned: always
        sample: [{argstring: -exit_code 0, date-ended: {date: '2021-10-06T13:05:18Z', unixtime: 1633525518386},
            date-started: {date: '2021-10-06T13:05:15Z', unixtime: 1633525515026}, description: 'Plugin[com.batix.rundeck.plugins.AnsiblePlaybookInlineWorkflowStep,
              nodeStep: false]', executionType: user, href: 'https://rundeck.example.org/api/39/execution/1',
            id: 1, job: {averageDuration: 6381, description: '', group: '', href: 'https://rundeck.example.org/api/39/job/697af0c4-72d3-4c15-86a3-b5bfe3c6cb6a',
              id: 697af0c4-72d3-4c15-86a3-b5bfe3c6cb6a, name: Test, options: {exit_code: '0'},
              permalink: 'https://rundeck.example.org/project/myproject/job/show/697af0c4-72d3-4c15-86a3-b5bfe3c6cb6a',
              project: myproject}, permalink: 'https://rundeck.example.org/project/myproject/execution/show/1',
            project: myproject, serverUUID: 5b9a1438-fa3a-457e-b254-8f3d70338068, status: succeeded,
            user: admin}]
        type: list

   paging  Results pagination info.
        returned: success
        sample:
          count: 20
          max: 20
          offset: 0
          total: 100
        type: dict
        contains:

           count  Number of results in the response.
          returned: success
          type: int

           max  Maximum number of results per page.
          returned: success
          type: int

           offset  Offset from first of all results.
          returned: success
          type: int

           total  Total number of results.
          returned: success
          type: int

