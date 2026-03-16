> MODULE [1mcommunity.general.gitlab_instance_variable[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_instance_variable.py)

  Creates a instance variable if it does not exist.
  When a instance variable does exist, its value will be updated if
  the values are different.
  Support for instance variables requires GitLab >= 13.0.
  Variables which are not mentioned in the modules options, but are
  present on the GitLab instance, will either stay (`purge=false') or
  will be deleted (`purge=true').

[1mOPTIONS[0m (red indicates it is required):

   api_job_token  GitLab CI job token for logging in.
        default: null
        type: str

   api_oauth_token  GitLab OAuth token for logging in.
        default: null
        type: str

   api_password  The password to use for authentication against the
                 API.
        default: null
        type: str

   api_token  GitLab access token with API permissions.
        default: null
        type: str

   api_url  The resolvable endpoint for the API.
        default: null
        type: str

   api_username  The username to use for authentication against the
                 API.
        default: null
        type: str

   ca_path  The CA certificates bundle to use to verify GitLab server
            certificate.
        default: null
        type: str

   purge   When set to `true', delete all variables which are not
           mentioned in the task.
        default: false
        type: bool

   state   Create or delete instance variable.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  Whether or not to validate SSL certs when supplying
                   a HTTPS endpoint.
        default: true
        type: bool

   variables  A list of dictionaries that represents CI/CD variables.
        default: []
        elements: dict
        type: list
        suboptions:

           masked  Whether variable value is masked or not.
          default: false
          type: bool

           [1mname[0m  The name of the variable.
          type: str

           protected  Whether variable value is protected or not.
          default: false
          type: bool

           raw  Whether variable value is raw or not.
                Support for raw values requires GitLab >= 15.7.
          default: false
          type: bool
          added in: version 10.2.0 of community.general

           value  The variable value.
                  Required when `state=present'.
          default: null
          type: str

           variable_type  Whether a variable is an environment
                          variable (`env_var') or a file (`file').
          choices: [env_var, file]
          default: env_var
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

[1mREQUIREMENTS:[0m  python-gitlab python module, requests (Python
        library https://pypi.org/project/requests/)


[1mAUTHOR[0m: Benedikt Braunger (@benibr)

[1mEXAMPLES:[0m
- name: Set or update some CI/CD variables
  community.general.gitlab_instance_variable:
    api_url: https://gitlab.com
    api_token: secret_access_token
    purge: false
    variables:
      - name: ACCESS_KEY_ID
        value: abc1312cba
      - name: SECRET_ACCESS_KEY
        value: 1337
        masked: true
        protected: true
        variable_type: env_var

- name: Delete one variable
  community.general.gitlab_instance_variable:
    api_url: https://gitlab.com
    api_token: secret_access_token
    state: absent
    variables:
      - name: ACCESS_KEY_ID

[1mRETURN VALUES:[0m

   instance_variable  Four lists of the variablenames which were
                      added, updated, removed or exist.
        returned: always
        type: dict
        contains:

           added  A list of variables which were created.
          returned: always
          sample: [ACCESS_KEY_ID, SECRET_ACCESS_KEY]
          type: list

           removed  A list of variables which were deleted.
          returned: always
          sample: [ACCESS_KEY_ID, SECRET_ACCESS_KEY]
          type: list

           untouched  A list of variables which exist.
          returned: always
          sample: [ACCESS_KEY_ID, SECRET_ACCESS_KEY]
          type: list

           updated  A list pre-existing variables whose values have
                    been set.
          returned: always
          sample: [ACCESS_KEY_ID, SECRET_ACCESS_KEY]
          type: list

