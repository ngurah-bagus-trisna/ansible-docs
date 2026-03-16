> MODULE [1mcommunity.general.gitlab_project_badge[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_project_badge.py)

  This module allows to add and remove badges to/from a project.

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

   [1mimage_url[0m  The image URL of the badge.
              A badge is identified by this URL.
        type: str

   [1mlink_url[0m  The URL associated with the badge.
        type: str

   [1mproject[0m  The name (or full path) of the GitLab project the badge is
            added to/removed from.
        type: str

   state   State of the badge in the project.
           On `present', it adds a badge to a GitLab project.
           On `absent', it removes a badge from a GitLab project.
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

[1mREQUIREMENTS:[0m  `owner' or `maintainer' rights to project on the
        GitLab server, requests (Python library
        https://pypi.org/project/requests/)


[1mAUTHOR[0m: Guillaume MARTINEZ (@Lunik)

[1mEXAMPLES:[0m
- name: Add a badge to a GitLab Project
  community.general.gitlab_project_badge:
    api_url: 'https://example.gitlab.com'
    api_token: 'Your-Private-Token'
    project: projectname
    state: present
    link_url: 'https://example.gitlab.com/%{project_path}'
    image_url: 'https://example.gitlab.com/%{project_path}/badges/%{default_branch}/pipeline.svg'

- name: Remove a badge from a GitLab Project
  community.general.gitlab_project_badge:
    api_url: 'https://example.gitlab.com'
    api_token: 'Your-Private-Token'
    project: projectname
    state: absent
    link_url: 'https://example.gitlab.com/%{project_path}'
    image_url: 'https://example.gitlab.com/%{project_path}/badges/%{default_branch}/pipeline.svg'

[1mRETURN VALUES:[0m

   badge   The badge information.
        returned: when `state=present'
        sample:
          id: 1
          image_url: https://shields.io/my/badge
          kind: project
          link_url: http://example.com/ci_status.svg?project=%{project_path}&ref=%{default_branch}
          rendered_image_url: https://shields.io/my/badge
          rendered_link_url: http://example.com/ci_status.svg?project=example-org/example-project&ref=master
        type: dict

