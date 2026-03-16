> MODULE [1mcommunity.general.gitlab_merge_request[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_merge_request.py)

  Creates a merge request if it does not exist.
  When a single merge request does exist, it will be updated if the
  provided parameters are different.
  When a single merge request does exist and `state=absent', the merge
  request will be deleted.
  When multiple merge requests are detected, the task fails.
  Existing merge requests are matched based on `title',
  `source_branch', `target_branch', and `state_filter' filters.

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

   assignee_ids  Comma separated list of assignees usernames omitting
                 `@' character.
                 Set to empty string to unassign all assignees.
        default: null
        type: str

   ca_path  The CA certificates bundle to use to verify GitLab server
            certificate.
        default: null
        type: str

   description  A description for the merge request.
                Gets overridden by a content of file specified at
                `description_path', if found.
        default: null
        type: str

   description_path  A path of file containing merge request's
                     description.
                     Accepts MarkDown formatted files.
        default: null
        type: path

   labels  Comma separated list of label names.
        default: ''
        type: str

   [1mproject[0m  The path or name of the project.
        type: str

   remove_source_branch  Flag indicating if a merge request should
                         remove the source branch when merging.
        default: false
        type: bool

   reviewer_ids  Comma separated list of reviewers usernames omitting
                 `@' character.
                 Set to empty string to unassign all reviewers.
        default: null
        type: str

   [1msource_branch[0m  Merge request's source branch.
                  Ignored while updating existing merge request.
        type: str

   state   Create or delete merge request.
        choices: [present, absent]
        default: present
        type: str

   state_filter  Filter specifying state of merge requests while
                 searching.
        choices: [opened, closed, locked, merged]
        default: opened
        type: str

   [1mtarget_branch[0m  Merge request's target branch.
        type: str

   [1mtitle[0m   A title for the merge request.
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


[1mAUTHOR[0m: zvaraondrej (@zvaraondrej)

[1mEXAMPLES:[0m
- name: Create Merge Request from branch1 to branch2
  community.general.gitlab_merge_request:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    source_branch: branch1
    target_branch: branch2
    title: "Ansible demo MR"
    description: "Demo MR description"
    labels: "Ansible,Demo"
    state_filter: "opened"
    remove_source_branch: true
    state: present

- name: Delete Merge Request from branch1 to branch2
  community.general.gitlab_merge_request:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    source_branch: branch1
    target_branch: branch2
    title: "Ansible demo MR"
    state_filter: "opened"
    state: absent

[1mRETURN VALUES:[0m

   mr      API object.
        returned: success
        type: dict

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

