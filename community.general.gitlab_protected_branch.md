> MODULE [1mcommunity.general.gitlab_protected_branch[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_protected_branch.py)

  (un)Marking existing branches for protection.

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

   merge_access_levels  Access levels allowed to merge.
        choices: [maintainer, developer, nobody]
        default: maintainer
        type: str

   [1mname[0m    The name of the branch that needs to be protected.
           Can make use a wildcard character for like `production/*'
           or just have `main' or `develop' as value.
        type: str

   [1mproject[0m  The path and name of the project.
        type: str

   push_access_level  Access levels allowed to push.
        choices: [maintainer, developer, nobody]
        default: maintainer
        type: str

   state   Create or delete protected branch.
        choices: [present, absent]
        default: present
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

[1mREQUIREMENTS:[0m  python-gitlab >= 2.3.0, requests (Python library
        https://pypi.org/project/requests/)


[1mAUTHOR[0m: Werner Dijkerman (@dj-wasabi)

[1mEXAMPLES:[0m
- name: Create protected branch on main
  community.general.gitlab_protected_branch:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "dj-wasabi/collection.general"
    name: main
    merge_access_levels: maintainer
    push_access_level: nobody

