> MODULE [1mcommunity.general.github_webhook_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/github_webhook_info.py)

  Query information about GitHub webhooks.

[1mOPTIONS[0m (red indicates it is required):

   github_url  Base URL of the GitHub API.
        default: https://api.github.com
        type: str

   password  Password to authenticate to GitHub with.
        default: null
        type: str

   [1mrepository[0m  Full name of the repository to configure a hook for.
        aliases: [repo]
        type: str

   token   Token to authenticate to GitHub with.
        default: null
        type: str

   [1muser[0m    User to authenticate to GitHub as.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mREQUIREMENTS:[0m  PyGithub >= 1.3.5


[1mAUTHOR[0m: Chris St. Pierre (@stpierre)

[1mEXAMPLES:[0m
- name: List hooks for a repository (password auth)
  community.general.github_webhook_info:
    repository: ansible/ansible
    user: "{{ github_user }}"
    password: "{{ github_password }}"
  register: ansible_webhooks

- name: List hooks for a repository on GitHub Enterprise (token auth)
  community.general.github_webhook_info:
    repository: myorg/myrepo
    user: "{{ github_user }}"
    token: "{{ github_user_api_token }}"
    github_url: https://github.example.com/api/v3/
  register: myrepo_webhooks

[1mRETURN VALUES:[0m

   hooks   A list of hooks that exist for the repo.
        elements: dict
        returned: always
        sample: [{active: true, content_type: json, events: [issue_comment, pull_request], has_shared_secret: true,
            id: 6206, insecure_ssl: '1', last_response: {code: 200, message: OK, status: active},
            url: 'https://jenkins.example.com/ghprbhook/'}]
        type: list

