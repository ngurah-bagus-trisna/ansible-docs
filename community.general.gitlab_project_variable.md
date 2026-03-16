> MODULE [1mcommunity.general.gitlab_project_variable[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_project_variable.py)

  When a project variable does not exist, it will be created.
  When a project variable does exist, its value will be updated when
  the values are different.
  Variables which are untouched in the playbook, but are not untouched
  in the GitLab project, they stay untouched (`purge=false') or will
  be deleted (`purge=true').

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

   [1mproject[0m  The path and name of the project.
        type: str

   purge   When set to true, all variables which are not untouched in
           the task will be deleted.
        default: false
        type: bool

   state   Create or delete project variable.
           Possible values are present and absent.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  Whether or not to validate SSL certs when supplying
                   a HTTPS endpoint.
        default: true
        type: bool

   variables  A list of dictionaries that represents CI/CD variables.
              This module works internal with this structure, even if
              the older `vars' parameter is used.
        default: []
        elements: dict
        type: list
        suboptions:

           environment_scope  The scope for the variable.
                              Support for
                              `variables[].environment_scope' requires
                              GitLab Premium >= 13.11.
          default: '*'
          type: str

           masked  Whether variable value is masked or not.
                   Support for masked values requires GitLab >= 11.10.
          default: false
          type: bool

           [1mname[0m  The name of the variable.
          type: str

           protected  Whether variable value is protected or not.
                      Support for protected values requires GitLab >=
                      9.3.
          default: false
          type: bool

           raw  Whether variable value is raw or not.
                Support for raw values requires GitLab >= 15.7.
          default: false
          type: bool
          added in: version 7.4.0 of community.general

           value  The variable value.
                  Required when `state=present'.
          default: null
          type: str

           variable_type  Whether a variable is an environment
                          variable (`env_var') or a file (`file').
                          Support for `variables[].variable_type'
                          requires GitLab >= 11.11.
          choices: [env_var, file]
          default: env_var
          type: str

   vars    When the list element is a simple key-value pair, masked,
           raw and protected will be set to false.
           When the list element is a dict with the keys `value',
           `masked', `raw' and `protected', the user can have full
           control about whether a value should be masked, raw,
           protected or both.
           Support for protected values requires GitLab >= 9.3.
           Support for masked values requires GitLab >= 11.10.
           Support for raw values requires GitLab >= 15.7.
           Support for environment_scope requires GitLab Premium >=
           13.11.
           Support for variable_type requires GitLab >= 11.11.
           A `value' must be a string or a number.
           Field `variable_type' must be a string with either
           `env_var', which is the default, or `file'.
           Field `environment_scope' must be a string defined by scope
           environment.
           When a value is masked, it must be in Base64 and have a
           length of at least 8 characters. See GitLab documentation
           on acceptable values for a masked variable
           (https://docs.gitlab.com/ce/ci/variables/#masked-variables).
        default: {}
        type: dict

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


[1mAUTHOR[0m: Markus Bergholz (@markuman)

[1mEXAMPLES:[0m
- name: Set or update some CI/CD variables
  community.general.gitlab_project_variable:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: markuman/dotfiles
    purge: false
    variables:
      - name: ACCESS_KEY_ID
        value: abc123
      - name: SECRET_ACCESS_KEY
        value: dassgrfaeui8989
        masked: true
        protected: true
        environment_scope: production

- name: Set or update some CI/CD variables
  community.general.gitlab_project_variable:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: markuman/dotfiles
    purge: false
    vars:
      ACCESS_KEY_ID: abc123
      SECRET_ACCESS_KEY:
        value: 3214cbad
        masked: true
        protected: true
        variable_type: env_var
        environment_scope: '*'

- name: Set or update some CI/CD variables with raw value
  community.general.gitlab_project_variable:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: markuman/dotfiles
    purge: false
    vars:
      ACCESS_KEY_ID: abc123
      SECRET_ACCESS_KEY:
        value: 3214cbad
        masked: true
        protected: true
        raw: true
        variable_type: env_var
        environment_scope: '*'

- name: Set or update some CI/CD variables with expandable value
  community.general.gitlab_project_variable:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: markuman/dotfiles
    purge: false
    vars:
      ACCESS_KEY_ID: abc123
      SECRET_ACCESS_KEY:
        value: '$MY_OTHER_VARIABLE'
        masked: true
        protected: true
        raw: false
        variable_type: env_var
        environment_scope: '*'

- name: Delete one variable
  community.general.gitlab_project_variable:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: markuman/dotfiles
    state: absent
    vars:
      ACCESS_KEY_ID: abc123

[1mRETURN VALUES:[0m

   project_variable  Four lists of the variablenames which were added,
                     updated, removed or exist.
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

           updated  A list of variables whose values were changed.
          returned: always
          sample: [ACCESS_KEY_ID, SECRET_ACCESS_KEY]
          type: list

