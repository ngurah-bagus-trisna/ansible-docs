> MODULE [1mcommunity.general.gitlab_hook[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_hook.py)

  Adds, updates and removes project hook.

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

   [1mhook_url[0m  The URL that you want GitLab to post to, this is used as
             the primary key for updates and deletion.
        type: str

   hook_validate_certs  Whether GitLab will do SSL verification when
                        triggering the hook.
        aliases: [enable_ssl_verification]
        default: false
        type: bool

   issues_events  Trigger hook on issues events.
        default: false
        type: bool

   job_events  Trigger hook on job events.
        default: false
        type: bool

   merge_requests_events  Trigger hook on merge requests events.
        default: false
        type: bool

   note_events  Trigger hook on note events or when someone adds a
                comment.
        default: false
        type: bool

   pipeline_events  Trigger hook on pipeline events.
        default: false
        type: bool

   [1mproject[0m  ID or Full path of the project in the form of group/name.
        type: str

   push_events  Trigger hook on push events.
        default: true
        type: bool

   push_events_branch_filter  Branch name of wildcard to trigger hook
                              on push events.
        default: ''
        type: str

   releases_events  Trigger hook on release events.
        default: null
        type: bool

   state   When `present' the hook will be updated to match the input
           or created if it does not exist.
           When `absent' hook will be deleted if it exists.
        choices: [present, absent]
        default: present
        type: str

   tag_push_events  Trigger hook on tag push events.
        default: false
        type: bool

   token   Secret token to validate hook messages at the receiver.
           If this is present it will always result in a change as it
           cannot be retrieved from GitLab.
           Will show up in the X-GitLab-Token HTTP request header.
        default: null
        type: str

   validate_certs  Whether or not to validate SSL certs when supplying
                   a HTTPS endpoint.
        default: true
        type: bool

   wiki_page_events  Trigger hook on wiki events.
        default: false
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
- name: "Adding a project hook"
  community.general.gitlab_hook:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    project: "my_group/my_project"
    hook_url: "https://my-ci-server.example.com/gitlab-hook"
    state: present
    push_events: true
    tag_push_events: true
    token: "my-super-secret-token-that-my-ci-server-will-check"

- name: "Delete the previous hook"
  community.general.gitlab_hook:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    project: "my_group/my_project"
    hook_url: "https://my-ci-server.example.com/gitlab-hook"
    state: absent

- name: "Delete a hook by numeric project id"
  community.general.gitlab_hook:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    project: 10
    hook_url: "https://my-ci-server.example.com/gitlab-hook"
    state: absent

[1mRETURN VALUES:[0m

   error   The error message returned by the GitLab API.
        returned: failed
        sample: '400: path is already in use'
        type: str

   hook    API object.
        returned: always
        type: dict

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

   result  JSON parsed response from the server.
        returned: always
        type: dict

