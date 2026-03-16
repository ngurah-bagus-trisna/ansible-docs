> MODULE [1mcommunity.general.github_webhook[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/github_webhook.py)

  Create and delete GitHub webhooks.

[1mOPTIONS[0m (red indicates it is required):

   active  Whether or not the hook is active.
        default: true
        type: bool

   content_type  The media type used to serialize the payloads.
        choices: [form, json]
        default: form
        type: str

   events  A list of GitHub events the hook is triggered for. Events
           are listed at
           https://developer.github.com/v3/activity/events/types/.
           Required unless `state=absent'.
        default: null
        elements: str
        type: list

   github_url  Base URL of the GitHub API.
        default: https://api.github.com
        type: str

   insecure_ssl  Flag to indicate that GitHub should skip SSL
                 verification when calling the hook.
        default: false
        type: bool

   password  Password to authenticate to GitHub with.
        default: null
        type: str

   [1mrepository[0m  Full name of the repository to configure a hook for.
        aliases: [repo]
        type: str

   secret  The shared secret between GitHub and the payload URL.
        default: null
        type: str

   state   Whether the hook should be present or absent.
        choices: [absent, present]
        default: present
        type: str

   token   Token to authenticate to GitHub with.
        default: null
        type: str

   [1murl[0m     URL to which payloads will be delivered.
        type: str

   [1muser[0m    User to authenticate to GitHub as.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  PyGithub >= 1.3.5


[1mAUTHOR[0m: Chris St. Pierre (@stpierre)

[1mEXAMPLES:[0m
- name: Create a new webhook that triggers on push (password auth)
  community.general.github_webhook:
    repository: ansible/ansible
    url: https://www.example.com/hooks/
    events:
      - push
    user: "{{ github_user }}"
    password: "{{ github_password }}"

- name: Create a new webhook in a github enterprise installation with multiple event triggers (token auth)
  community.general.github_webhook:
    repository: myorg/myrepo
    url: https://jenkins.example.com/ghprbhook/
    content_type: json
    secret: "{{ github_shared_secret }}"
    insecure_ssl: true
    events:
      - issue_comment
      - pull_request
    user: "{{ github_user }}"
    token: "{{ github_user_api_token }}"
    github_url: https://github.example.com

- name: Delete a webhook (password auth)
  community.general.github_webhook:
    repository: ansible/ansible
    url: https://www.example.com/hooks/
    state: absent
    user: "{{ github_user }}"
    password: "{{ github_password }}"

[1mRETURN VALUES:[0m

   hook_id  The GitHub ID of the hook created/updated.
        returned: when state is 'present'
        sample: 6206
        type: int

