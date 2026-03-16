> MODULE [1mcommunity.general.gitlab_project_access_token[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_project_access_token.py)

  Creates and revokes project access tokens.

[1mOPTIONS[0m (red indicates it is required):

   access_level  Access level of the access token.
        choices: [guest, reporter, developer, maintainer, owner]
        default: maintainer
        type: str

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

   [1mexpires_at[0m  Expiration date of the access token in `YYYY-MM-DD'
               format.
               Make sure to quote this value in YAML to ensure it is
               kept as a string and not interpreted as a YAML date.
        type: str

   [1mname[0m    Access token's name.
        type: str

   [1mproject[0m  ID or full path of project in the form of group/name.
        type: str

   recreate  Whether the access token will be recreated if it already
             exists.
             When `never' the token will never be recreated.
             When `always' the token will always be recreated.
             When `state_change' the token will be recreated if there
             is a difference between desired state and actual state.
        choices: [never, always, state_change]
        default: never
        type: str

   [1mscopes[0m  Scope of the access token.
        aliases: [scope]
        choices: [api, read_api, read_registry, write_registry, read_repository, write_repository,
          create_runner, ai_features, k8s_proxy]
        elements: str
        type: list

   state   When `present' the access token will be added to the
           project if it does not exist.
           When `absent' it will be removed from the project if it
           exists.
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

[1mNOTES:[0m
      * Access tokens can not be changed. If a parameter needs
        to be changed, an acceess token has to be recreated.
        Whether tokens will be recreated is controlled by the
        `recreate' option, which defaults to `never'.
      * Token string is contained in the result only when access
        token is created or recreated. It can not be fetched
        afterwards.
      * Token matching is done by comparing `name' option.

[1mREQUIREMENTS:[0m  python-gitlab >= 3.1.0, requests (Python library
        https://pypi.org/project/requests/)


[1mAUTHOR[0m: Zoran Krleza (@pixslx)

[1mEXAMPLES:[0m
- name: "Creating a project access token"
  community.general.gitlab_project_access_token:
    api_url: https://gitlab.example.com/
    api_token: "somegitlabapitoken"
    project: "my_group/my_project"
    name: "project_token"
    expires_at: "2024-12-31"
    access_level: developer
    scopes:
      - api
      - read_api
      - read_repository
      - write_repository
    state: present

- name: "Revoking a project access token"
  community.general.gitlab_project_access_token:
    api_url: https://gitlab.example.com/
    api_token: "somegitlabapitoken"
    project: "my_group/my_project"
    name: "project_token"
    expires_at: "2024-12-31"
    scopes:
      - api
      - read_api
      - read_repository
      - write_repository
    state: absent

- name: "Change (recreate) existing token if its actual state is different than desired state"
  community.general.gitlab_project_access_token:
    api_url: https://gitlab.example.com/
    api_token: "somegitlabapitoken"
    project: "my_group/my_project"
    name: "project_token"
    expires_at: "2024-12-31"
    scopes:
      - api
      - read_api
      - read_repository
      - write_repository
    recreate: state_change
    state: present

[1mRETURN VALUES:[0m

   access_token  API object.
                 Only contains the value of the token if the token was
                 created or recreated.
        returned: success and `state=present'
        type: dict

