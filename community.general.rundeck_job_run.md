> MODULE [1mcommunity.general.rundeck_job_run[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rundeck_job_run.py)

  This module runs a Rundeck job specified by ID.

[1mOPTIONS[0m (red indicates it is required):

   abort_on_timeout  Send a job abort request if exceeded the
                     `wait_execution_timeout' specified.
        default: false
        type: bool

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

   filter_nodes  Filter the nodes where the jobs must run.
                 See
                 https://docs.rundeck.com/docs/manual/11-node-filters.html#node-filter-syntax.
        default: null
        type: str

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

   job_options  The job options for the steps.
                Numeric values must be quoted.
        default: null
        type: dict

   loglevel  Log level configuration.
        choices: [debug, verbose, info, warn, error]
        default: info
        type: str

   run_at_time  Schedule the job execution to run at specific date and
                time.
                ISO-8601 date and time format like
                `2021-10-05T15:45:00-03:00'.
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

   wait_execution  Wait until the job finished the execution.
        default: true
        type: bool

   wait_execution_delay  Delay, in seconds, between job execution
                         status check requests.
        default: 5
        type: int

   wait_execution_timeout  Job execution wait timeout in seconds.
                           If the timeout is reached, the job will be
                           aborted.
                           Keep in mind that there is a sleep based on
                           `wait_execution_delay' after each job
                           status check.
        default: 120
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Phillipe Smith (@phsmith)

[1mEXAMPLES:[0m
- name: Run a Rundeck job
  community.general.rundeck_job_run:
    url: "https://rundeck.example.org"
    api_version: 39
    api_token: "mytoken"
    job_id: "xxxxxxxxxxxxxxxxx"
  register: rundeck_job_run

- name: Show execution info
  ansible.builtin.debug:
    var: rundeck_job_run.execution_info

- name: Run a Rundeck job with options
  community.general.rundeck_job_run:
    url: "https://rundeck.example.org"
    api_version: 39
    api_token: "mytoken"
    job_id: "xxxxxxxxxxxxxxxxx"
    job_options:
      option_1: "value_1"
      option_2: "value_3"
      option_3: "value_3"
  register: rundeck_job_run

- name: Run a Rundeck job with timeout, delay between status check and abort on timeout
  community.general.rundeck_job_run:
    url: "https://rundeck.example.org"
    api_version: 39
    api_token: "mytoken"
    job_id: "xxxxxxxxxxxxxxxxx"
    wait_execution_timeout: 30
    wait_execution_delay: 10
    abort_on_timeout: true
  register: rundeck_job_run

- name: Schedule a Rundeck job
  community.general.rundeck_job_run:
    url: "https://rundeck.example.org"
    api_version: 39
    api_token: "mytoken"
    job_id: "xxxxxxxxxxxxxxxxx"
    run_at_time: "2021-10-05T15:45:00-03:00"
  register: rundeck_job_schedule

- name: Fire-and-forget a Rundeck job
  community.general.rundeck_job_run:
    url: "https://rundeck.example.org"
    api_version: 39
    api_token: "mytoken"
    job_id: "xxxxxxxxxxxxxxxxx"
    wait_execution: false
  register: rundeck_job_run

[1mRETURN VALUES:[0m

   execution_info  Rundeck job execution metadata.
        returned: always
        sample:
          execution_info:
            argstring: -exit_code 0
            date-ended:
              date: '2021-10-05T15:50:26Z'
              unixtime: 1633449026358
            date-started:
              date: '2021-10-05T15:50:20Z'
              unixtime: 1633449020784
            description: sleep 5 && echo 'Test!' && exit ${option.exit_code}
            executionType: user
            href: https://rundeck.example.org/api/39/execution/1
            id: 1
            job:
              averageDuration: 4917
              description: ''
              group: ''
              href: https://rundeck.example.org/api/39/job/697af0c4-72d3-4c15-86a3-b5bfe3c6cb6a
              id: 697af0c4-72d3-4c15-86a3-b5bfe3c6cb6a
              name: Test
              options:
                exit_code: '0'
              permalink: https://rundeck.example.org/project/myproject/job/show/697af0c4-72d3-4c15-86a3-b5bfe3c6cb6a
              project: myproject
            output: Test!
            permalink: https://rundeck.example.org/project/myproject/execution/show/1
            project: myproject
            serverUUID: 5b9a1438-fa3a-457e-b254-8f3d70338068
            status: succeeded
            successfulNodes:
            - localhost
            user: admin
          msg: Job execution succeeded!
        type: dict

