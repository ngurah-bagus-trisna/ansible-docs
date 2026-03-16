> MODULE [1mcommunity.general.gitlab_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_group.py)

  When the group does not exist in GitLab, it will be created.
  When the group does exist and state=absent, the group will be
  deleted.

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

   auto_devops_enabled  Default to Auto DevOps pipeline for all
                        projects within this group.
        default: null
        type: bool

   avatar_path  Absolute path image to configure avatar. File size
                should not exceed 200 kb.
                This option is only used on creation, not for updates.
        default: null
        type: path

   ca_path  The CA certificates bundle to use to verify GitLab server
            certificate.
        default: null
        type: str

   default_branch  All merge requests and commits are made against
                   this branch unless you specify a different one.
        default: null
        type: str

   description  A description for the group.
        default: null
        type: str

   enabled_git_access_protocol  `all' means SSH and HTTP(S) is
                                enabled.
                                `ssh' means only SSH is enabled.
                                `http' means only HTTP(S) is enabled.
                                Only available for top level groups.
        choices: [all, ssh, http]
        default: null
        type: str

   force_delete  Force delete group even if projects in it.
                 Used only when `state=absent'.
        default: false
        type: bool

   lfs_enabled  Projects in this group can use Git LFS.
        default: null
        type: bool

   lock_duo_features_enabled  Enforce GitLab Duo features for all
                              subgroups.
                              Only available for top level groups.
        default: null
        type: bool

   membership_lock  Users cannot be added to projects in this group.
        default: null
        type: bool

   mentions_disabled  Group mentions are disabled.
        default: null
        type: bool

   [1mname[0m    Name of the group you want to create.
        type: str

   parent  Allow to create subgroups.
           ID or Full path of parent group in the form of group/name.
        default: null
        type: str

   path    The path of the group you want to create, this will be
           api_url/group_path.
           If not supplied, the group_name will be used.
        default: null
        type: str

   prevent_forking_outside_group  Prevent forking outside of the
                                  group.
        default: null
        type: bool

   prevent_sharing_groups_outside_hierarchy  Members cannot invite
                                             groups outside of this
                                             group and its subgroups.
                                             Only available for top
                                             level groups.
        default: null
        type: bool

   project_creation_level  Determine if developers can create projects
                           in the group.
        choices: [developer, maintainer, noone]
        default: null
        type: str

   request_access_enabled  Users can request access (if visibility is
                           public or internal).
        default: null
        type: bool

   require_two_factor_authentication  Require all users in this group
                                      to setup two-factor
                                      authentication.
        default: null
        type: bool

   service_access_tokens_expiration_enforced  Service account token
                                              expiration.
                                              Changes will not affect
                                              existing token
                                              expiration dates.
                                              Only available for top
                                              level groups.
        default: null
        type: bool

   share_with_group_lock  Projects cannot be shared with other groups.
        default: null
        type: bool

   state   Create or delete group.
           Possible values are present and absent.
        choices: [present, absent]
        default: present
        type: str

   subgroup_creation_level  Allowed to create subgroups.
        choices: [maintainer, owner]
        default: null
        type: str

   two_factor_grace_period  Delay 2FA enforcement (hours).
        default: null
        type: str

   validate_certs  Whether or not to validate SSL certs when supplying
                   a HTTPS endpoint.
        default: true
        type: bool

   visibility  Default visibility of the group.
        choices: [private, internal, public]
        default: private
        type: str

   wiki_access_level  `enabled' means everyone can access the wiki.
                      `private' means only members of this group can
                      access the wiki.
                      `disabled' means group-level wiki is disabled.
        choices: [enabled, private, disabled]
        default: null
        type: str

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


[1mAUTHOR[0m: Werner Dijkerman (@dj-wasabi), Guillaume Martinez (@Lunik)

[1mEXAMPLES:[0m
- name: "Delete GitLab Group"
  community.general.gitlab_group:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    name: my_first_group
    state: absent

- name: "Create GitLab Group"
  community.general.gitlab_group:
    api_url: https://gitlab.example.com/
    validate_certs: true
    api_username: dj-wasabi
    api_password: "MySecretPassword"
    name: my_first_group
    path: my_first_group
    state: present

# The group will by created at https://gitlab.dj-wasabi.local/super_parent/parent/my_first_group
- name: "Create GitLab SubGroup"
  community.general.gitlab_group:
    api_url: https://gitlab.example.com/
    validate_certs: true
    api_username: dj-wasabi
    api_password: "MySecretPassword"
    name: my_first_group
    path: my_first_group
    state: present
    parent: "super_parent/parent"

# Other group which only allows sub-groups - no projects
- name: "Create GitLab Group for SubGroups only"
  community.general.gitlab_group:
    api_url: https://gitlab.example.com/
    validate_certs: true
    api_username: dj-wasabi
    api_password: "MySecretPassword"
    name: my_main_group
    path: my_main_group
    state: present
    project_creation_level: noone
    auto_devops_enabled: false
    subgroup_creation_level: maintainer

[1mRETURN VALUES:[0m

   error   The error message returned by the GitLab API.
        returned: failed
        sample: '400: path is already in use'
        type: str

   group   API object.
        returned: always
        type: dict

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

   result  JSON-parsed response from the server.
        returned: always
        type: dict

