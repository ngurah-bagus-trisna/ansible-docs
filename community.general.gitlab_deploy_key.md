> MODULE [1mcommunity.general.gitlab_deploy_key[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_deploy_key.py)

  Adds, updates and removes project deploy keys.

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

   can_push  Whether this key can push to the project.
        default: false
        type: bool

   [1mkey[0m     Deploy key.
        type: str

   [1mproject[0m  ID or Full path of project in the form of group/name.
        type: str

   state   When `present' the deploy key added to the project if it
           does not exist.
           When `absent' it will be removed from the project if it
           exists.
        choices: [present, absent]
        default: present
        type: str

   [1mtitle[0m   Deploy key's title.
        type: str

   validate_certs  Whether or not to validate SSL certs when supplying
                   a HTTPS endpoint.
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

[1mREQUIREMENTS:[0m  python-gitlab python module, requests (Python
        library https://pypi.org/project/requests/)


[1mAUTHOR[0m: Marcus Watkins (@marwatk), Guillaume Martinez (@Lunik)

[1mEXAMPLES:[0m
- name: "Adding a project deploy key"
  community.general.gitlab_deploy_key:
    api_url: https://gitlab.example.com/
    api_token: "{{ api_token }}"
    project: "my_group/my_project"
    title: "Jenkins CI"
    state: present
    key: "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAIEAiPWx6WM4lhHNedGfBpPJNPpZ7yKu+dnn1SJejgt4596k6YjzGGphH2TUxwKzxcKDKKezwkpfnxPkSMkuEspGRt/aZZ9w..."

- name: "Update the above deploy key to add push access"
  community.general.gitlab_deploy_key:
    api_url: https://gitlab.example.com/
    api_token: "{{ api_token }}"
    project: "my_group/my_project"
    title: "Jenkins CI"
    state: present
    can_push: true

- name: "Remove the previous deploy key from the project"
  community.general.gitlab_deploy_key:
    api_url: https://gitlab.example.com/
    api_token: "{{ api_token }}"
    project: "my_group/my_project"
    state: absent
    key: "ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAIEAiPWx6WM4lhHNedGfBpPJNPpZ7yKu+dnn1SJejgt4596k6YjzGGphH2TUxwKzxcKDKKezwkpfnxPkSMkuEspGRt/aZZ9w..."

[1mRETURN VALUES:[0m

   deploy_key  API object.
        returned: always
        type: dict

   error   The error message returned by the GitLab API.
        returned: failed
        sample: '400: key is already in use'
        type: str

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

   result  JSON-parsed response from the server.
        returned: always
        type: dict

