> MODULE [1mcommunity.general.gitlab_runner[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_runner.py)

  Register, update and delete runners on GitLab Server side with the
  GitLab API.
  All operations are performed using the GitLab API v4.
  For details, consult the full API documentation at
  https://docs.gitlab.com/ee/api/runners.html and
  https://docs.gitlab.com/ee/api/users.html#create-a-runner-linked-to-a-user.
  A valid private API token is required for all operations. You can
  create as many tokens as you like using the GitLab web interface at
  https://$GITLAB_URL/profile/personal_access_tokens.
  A valid registration token is required for registering a new runner.
  To create shared runners, you need to ask your administrator to give
  you this token. It can be found at
  https://$GITLAB_URL/admin/runners/.
  This module does not handle the `gitlab-runner' process part, but
  only manages the runner on GitLab Server side through its API. Once
  the module has created the runner, you may use the generated token
  to run `gitlab-runner register' command.

[1mOPTIONS[0m (red indicates it is required):

   access_level  Determines if a runner can pick up jobs only from
                 protected branches.
                 If `access_level_on_creation' is not explicitly set
                 to `true', this option is ignored on registration and
                 is only applied on updates.
                 If set to `not_protected', runner can pick up jobs
                 from both protected and unprotected branches.
                 If set to `ref_protected', runner can pick up jobs
                 only from protected branches.
                 Before community.general 8.0.0 the default was
                 `ref_protected'. This was changed to no default in
                 community.general 8.0.0. If this option is not
                 specified explicitly, GitLab will use `not_protected'
                 on creation, and the value set will not be changed on
                 any updates.
        choices: [not_protected, ref_protected]
        default: null
        type: str

   access_level_on_creation  Whether the runner should be registered
                             with an access level or not.
                             If set to `true', the value of
                             `access_level' is used for runner
                             registration.
                             If set to `false', GitLab registers the
                             runner with the default access level.
                             The default of this option changed to
                             `true' in community.general 7.0.0.
                             Before, it was `false'.
        default: true
        type: bool

   active  Define if the runners is immediately active after creation.
           Mutually exclusive with `paused'.
        default: true
        type: bool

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

   [1mdescription[0m  The unique name of the runner.
        aliases: [name]
        type: str

   group   ID or full path of the group in the form group/subgroup.
           Mutually exclusive with `owned' and `project'.
           Must be group's numeric ID if `registration_token' is not
           set and `state=present'.
        default: null
        type: str

   locked  Determines if the runner is locked or not.
        default: false
        type: bool

   maximum_timeout  The maximum time that a runner has to complete a
                    specific job.
        default: 3600
        type: int

   owned   Searches only runners available to the user when searching
           for existing, when false admin token required.
           Mutually exclusive with `project' since community.general
           4.5.0.
           Mutually exclusive with `group'.
        default: false
        type: bool

   paused  Define if the runners is active or paused after creation.
           Mutually exclusive with `active'.
        default: false
        type: bool

   project  ID or full path of the project in the form of group/name.
            Mutually exclusive with `owned' since community.general
            4.5.0.
            Mutually exclusive with `group'.
            Must be project's numeric ID if `registration_token' is
            not set and `state=present'.
        default: null
        type: str

   registration_token  The registration token is used to register new
                       runners before GitLab 16.0.
                       Required if `state=present' for GitLab < 16.0.
                       If set, the runner will be created using the
                       old runner creation workflow.
                       If not set, the runner will be created using
                       the new runner creation workflow, introduced in
                       GitLab 16.0.
                       If not set, requires python-gitlab >= 4.0.0.
        default: null
        type: str

   run_untagged  Run untagged jobs or not.
        default: true
        type: bool

   state   Make sure that the runner with the same name exists with
           the same configuration or delete the runner with the same
           name.
        choices: [present, absent]
        default: present
        type: str

   tag_list  The tags that apply to the runner.
        default: []
        elements: str
        type: list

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
      * To create a new runner at least the `api_token',
        `description' and `api_url' options are required.
      * Runners need to have unique descriptions, since this
        attribute is used as key for idempotency.

[1mREQUIREMENTS:[0m  python-gitlab >= 1.5.0 for legacy runner
        registration workflow (runner registration
        token -
        https://docs.gitlab.com/runner/register/#register-with-a-runner-registration-token-deprecated),
        python-gitlab >= 4.0.0 for new runner
        registration workflow (runner authentication
        token -
        https://docs.gitlab.com/runner/register/#register-with-a-runner-authentication-token),
        requests (Python library
        https://pypi.org/project/requests/)


[1mAUTHOR[0m: Samy Coenen (@SamyCoenen), Guillaume Martinez (@Lunik)

[1mEXAMPLES:[0m
- name: Create an instance-level runner
  community.general.gitlab_runner:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    description: Docker Machine t1
    state: present
    active: true
    tag_list: ['docker']
    run_untagged: false
    locked: false
  register: runner # Register module output to run C(gitlab-runner register) command in another task

- name: Create a group-level runner
  community.general.gitlab_runner:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    description: Docker Machine t1
    state: present
    active: true
    tag_list: ['docker']
    run_untagged: false
    locked: false
    group: top-level-group/subgroup
  register: runner # Register module output to run C(gitlab-runner register) command in another task

- name: Create a project-level runner
  community.general.gitlab_runner:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    description: Docker Machine t1
    state: present
    active: true
    tag_list: ['docker']
    run_untagged: false
    locked: false
    project: top-level-group/subgroup/project
  register: runner # Register module output to run C(gitlab-runner register) command in another task

- name: "Register instance-level runner with registration token (deprecated)"
  community.general.gitlab_runner:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    registration_token: 4gfdsg345
    description: Docker Machine t1
    state: present
    active: true
    tag_list: ['docker']
    run_untagged: false
    locked: false
  register: runner # Register module output to run C(gitlab-runner register) command in another task

- name: "Delete runner"
  community.general.gitlab_runner:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    description: Docker Machine t1
    state: absent

- name: Delete an owned runner as a non-admin
  community.general.gitlab_runner:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    description: Docker Machine t1
    owned: true
    state: absent

- name: "Register a project-level runner with registration token (deprecated)"
  community.general.gitlab_runner:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    registration_token: 4gfdsg345
    description: MyProject runner
    state: present
    project: mygroup/mysubgroup/myproject
  register: runner # Register module output to run C(gitlab-runner register) command in another task

[1mRETURN VALUES:[0m

   error   The error message returned by the GitLab API.
        returned: failed
        sample: '400: path is already in use'
        type: str

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

   result  JSON-parsed response from the server.
        returned: always
        type: dict

   runner  API object.
        returned: always
        type: dict

