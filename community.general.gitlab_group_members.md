> MODULE [1mcommunity.general.gitlab_group_members[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_group_members.py)

  This module allows to add and remove members to/from a group, or
  change a member's access level in a group on GitLab.

[1mOPTIONS[0m (red indicates it is required):

   access_level  The access level for the user.
                 Required if `state=present', user state is set to
                 present.
                 Mutually exclusive with `gitlab_users_access'.
        choices: [guest, reporter, developer, maintainer, owner]
        default: null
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

   [1mgitlab_group[0m  The `full_path' of the GitLab group the member is
                 added to/removed from.
                 Setting this to `name' or `path' has been disallowed
                 since community.general 6.0.0. Use `full_path'
                 instead.
        type: str

   gitlab_user  A username or a list of usernames to add to/remove
                from the GitLab group.
                Mutually exclusive with `gitlab_users_access'.
        default: null
        elements: str
        type: list

   gitlab_users_access  Provide a list of user to access level
                        mappings.
                        Every dictionary in this list specifies a user
                        (by username) and the access level the user
                        should have.
                        Mutually exclusive with `gitlab_user' and
                        `access_level'.
                        Use together with `purge_users' to remove all
                        users not specified here from the group.
        default: null
        elements: dict
        type: list
        suboptions:

           [1maccess_level[0m  The access level for the user.
                         Required if `state=present', user state is
                         set to present.
          choices: [guest, reporter, developer, maintainer, owner]
          type: str

           [1mname[0m  A username or a list of usernames to add to/remove
                 from the GitLab group.
          type: str

   purge_users  Adds/remove users of the given access_level to match
                the given `gitlab_user'/`gitlab_users_access' list. If
                omitted do not purge orphaned members.
                Is only used when `state=present'.
        choices: [guest, reporter, developer, maintainer, owner]
        default: null
        elements: str
        type: list

   state   State of the member in the group.
           On `present', it adds a user to a GitLab group.
           On `absent', it removes a user from a GitLab group.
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

[1mREQUIREMENTS:[0m  administrator rights on the GitLab server,
        python-gitlab python module <= 1.15.0,
        requests (Python library
        https://pypi.org/project/requests/)


[1mAUTHOR[0m: Zainab Alsaffar (@zanssa)

[1mEXAMPLES:[0m
- name: Add a user to a GitLab Group
  community.general.gitlab_group_members:
    api_url: 'https://gitlab.example.com'
    api_token: 'Your-Private-Token'
    gitlab_group: groupname
    gitlab_user: username
    access_level: developer
    state: present

- name: Remove a user from a GitLab Group
  community.general.gitlab_group_members:
    api_url: 'https://gitlab.example.com'
    api_token: 'Your-Private-Token'
    gitlab_group: groupname
    gitlab_user: username
    state: absent

- name: Add a list of Users to A GitLab Group
  community.general.gitlab_group_members:
    api_url: 'https://gitlab.example.com'
    api_token: 'Your-Private-Token'
    gitlab_group: groupname
    gitlab_user:
      - user1
      - user2
    access_level: developer
    state: present

- name: Add a list of Users with Dedicated Access Levels to A GitLab Group
  community.general.gitlab_group_members:
    api_url: 'https://gitlab.example.com'
    api_token: 'Your-Private-Token'
    gitlab_group: groupname
    gitlab_users_access:
      - name: user1
        access_level: developer
      - name: user2
        access_level: maintainer
    state: present

- name: Add a user, remove all others which might be on this access level
  community.general.gitlab_group_members:
    api_url: 'https://gitlab.example.com'
    api_token: 'Your-Private-Token'
    gitlab_group: groupname
    gitlab_user: username
    access_level: developer
    pruge_users: developer
    state: present

- name: Remove a list of Users with Dedicated Access Levels to A GitLab Group
  community.general.gitlab_group_members:
    api_url: 'https://gitlab.example.com'
    api_token: 'Your-Private-Token'
    gitlab_group: groupname
    gitlab_users_access:
      - name: user1
        access_level: developer
      - name: user2
        access_level: maintainer
    state: absent

