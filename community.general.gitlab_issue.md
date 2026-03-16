> MODULE [1mcommunity.general.gitlab_issue[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_issue.py)

  Creates an issue if it does not exist.
  When an issue does exist, it will be updated if the provided
  parameters are different.
  When an issue does exist and `state=absent', the issue will be
  deleted.
  When multiple issues are detected, the task fails.
  Existing issues are matched based on `title' and `state_filter'
  filters.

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

   assignee_ids  A list of assignee usernames omitting `@' character.
                 Set to an empty array to unassign all assignees.
        default: null
        elements: str
        type: list

   ca_path  The CA certificates bundle to use to verify GitLab server
            certificate.
        default: null
        type: str

   description  A description of the issue.
                Gets overridden by a content of file specified at
                `description_path', if found.
        default: null
        type: str

   description_path  A path of file containing issue's description.
                     Accepts MarkDown formatted files.
        default: null
        type: path

   issue_type  Type of the issue.
        choices: [issue, incident, test_case]
        default: issue
        type: str

   labels  A list of label names.
           Set to an empty array to remove all labels.
        default: null
        elements: str
        type: list

   milestone_group_id  The path or numeric ID of the group hosting
                       desired milestone.
        default: null
        type: str

   milestone_search  The name of the milestone.
                     Set to empty string to unassign milestone.
        default: null
        type: str

   [1mproject[0m  The path or name of the project.
        type: str

   state   Create or delete issue.
        choices: [present, absent]
        default: present
        type: str

   state_filter  Filter specifying state of issues while searching.
        choices: [opened, closed]
        default: opened
        type: str

   [1mtitle[0m   A title for the issue. The title is used as a unique
           identifier to ensure idempotency.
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
- name: Create Issue
  community.general.gitlab_issue:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    title: "Ansible demo Issue"
    description: "Demo Issue description"
    labels:
      - Ansible
      - Demo
    assignee_ids:
      - testassignee
    state_filter: "opened"
    state: present

- name: Delete Issue
  community.general.gitlab_issue:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    title: "Ansible demo Issue"
    state_filter: "opened"
    state: absent

[1mRETURN VALUES:[0m

   issue   API object.
        returned: success
        type: dict

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

