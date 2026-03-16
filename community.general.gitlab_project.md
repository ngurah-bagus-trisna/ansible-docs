> MODULE [1mcommunity.general.gitlab_project[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_project.py)

  When the project does not exist in GitLab, it will be created.
  When the project does exist and `state=absent', the project will be
  deleted.
  When changes are made to the project, the project will be updated.

[1mOPTIONS[0m (red indicates it is required):

   allow_merge_on_skipped_pipeline  Allow merge when skipped pipelines
                                    exist.
        default: null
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

   avatar_path  Absolute path image to configure avatar. File size
                should not exceed 200 kb.
                This option is only used on creation, not for updates.
        default: null
        type: path

   builds_access_level  `private' means that repository CI/CD is
                        allowed only to project members.
                        `disabled' means that repository CI/CD is
                        disabled.
                        `enabled' means that repository CI/CD is
                        enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   ca_path  The CA certificates bundle to use to verify GitLab server
            certificate.
        default: null
        type: str

   ci_config_path  Custom path to the CI configuration file for this
                   project.
        default: null
        type: str

   container_expiration_policy  Project cleanup policy for its
                                container registry.
        default: null
        type: dict
        suboptions:

           cadence  How often cleanup should be run.
          choices: [1d, 7d, 14d, 1month, 3month]
          default: null
          type: str

           enabled  Enable the cleanup policy.
          default: null
          type: bool

           keep_n  Number of tags kept per image name.
                   `0' clears the field.
          choices: [0, 1, 5, 10, 25, 50, 100]
          default: null
          type: int

           name_regex  Destroy tags matching this regular expression.
          default: null
          type: str

           name_regex_keep  Keep tags matching this regular
                            expression.
          default: null
          type: str

           older_than  Destroy tags older than this.
                       `0d' clears the field.
          choices: [0d, 7d, 14d, 30d, 90d]
          default: null
          type: str

   container_registry_access_level  `private' means that container
                                    registry is allowed only to
                                    project members.
                                    `disabled' means that container
                                    registry is disabled.
                                    `enabled' means that container
                                    registry is enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   default_branch  The default branch name for this project.
                   For project creation, this option requires
                   `initialize_with_readme=true'.
                   For project update, the branch must exist.
                   Supports project's default branch update since
                   community.general 8.0.0.
        default: null
        type: str

   description  An description for the project.
        default: null
        type: str

   environments_access_level  `private' means that deployment to
                              environment is allowed only to project
                              members.
                              `disabled' means that deployment to
                              environment is disabled.
                              `enabled' means that deployment to
                              environment is enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   feature_flags_access_level  `private' means that feature rollout is
                               allowed only to project members.
                               `disabled' means that feature rollout
                               is disabled.
                               `enabled' means that feature rollout is
                               enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   forking_access_level  `private' means that repository forks is
                         allowed only to project members.
                         `disabled' means that repository forks are
                         disabled.
                         `enabled' means that repository forks are
                         enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   group   ID or the full path of the group of which this projects
           belongs to.
        default: null
        type: str

   import_url  Git repository which will be imported into gitlab.
               GitLab server needs read access to this git repository.
        default: null
        type: str

   infrastructure_access_level  `private' means that configuring
                                infrastructure is allowed only to
                                project members.
                                `disabled' means that configuring
                                infrastructure is disabled.
                                `enabled' means that configuring
                                infrastructure is enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   initialize_with_readme  Will initialize the project with a default
                           `README.md'.
                           Is only used when the project is created,
                           and ignored otherwise.
        default: false
        type: bool

   issues_access_level  `private' means that accessing issues tab is
                        allowed only to project members.
                        `disabled' means that accessing issues tab is
                        disabled.
                        `enabled' means that accessing issues tab is
                        enabled.
                        `issues_access_level' and `issues_enabled' are
                        mutually exclusive.
        choices: [private, disabled, enabled]
        default: null
        type: str

   issues_enabled  Whether you want to create issues or not.
                   `issues_access_level' and `issues_enabled' are
                   mutually exclusive.
        default: true
        type: bool

   lfs_enabled  Enable Git large file systems to manages large files
                such as audio, video, and graphics files.
        default: false
        type: bool

   merge_method  What requirements are placed upon merges.
                 Possible values are `merge', `rebase_merge' merge
                 commit with semi-linear history, `ff' fast-forward
                 merges only.
        choices: [ff, merge, rebase_merge]
        default: merge
        type: str

   merge_requests_enabled  If merge requests can be made or not.
        default: true
        type: bool

   model_registry_access_level  `private' means that accessing model
                                registry tab is allowed only to
                                project members.
                                `disabled' means that accessing model
                                registry tab is disabled.
                                `enabled' means that accessing model
                                registry tab is enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   monitor_access_level  `private' means that monitoring health is
                         allowed only to project members.
                         `disabled' means that monitoring health is
                         disabled.
                         `enabled' means that monitoring health is
                         enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   [1mname[0m    The name of the project.
        type: str

   only_allow_merge_if_all_discussions_are_resolved  All discussions
                                                     on a merge
                                                     request (MR) have
                                                     to be resolved.
        default: null
        type: bool

   only_allow_merge_if_pipeline_succeeds  Only allow merges if
                                          pipeline succeeded.
        default: null
        type: bool

   packages_enabled  Enable GitLab package repository.
        default: null
        type: bool

   pages_access_level  `private' means that accessing pages tab is
                       allowed only to project members.
                       `disabled' means that accessing pages tab is
                       disabled.
                       `enabled' means that accessing pages tab is
                       enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   path    The path of the project you want to create, this will be
           server_url/<group>/path.
           If not supplied, name will be used.
        default: null
        type: str

   releases_access_level  `private' means that accessing release is
                          allowed only to project members.
                          `disabled' means that accessing release is
                          disabled.
                          `enabled' means that accessing release is
                          enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   remove_source_branch_after_merge  Remove the source branch after
                                     merge.
        default: null
        type: bool

   repository_access_level  `private' means that accessing repository
                            is allowed only to project members.
                            `disabled' means that accessing repository
                            is disabled.
                            `enabled' means that accessing repository
                            is enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   security_and_compliance_access_level  `private' means that
                                         accessing security and
                                         complicance tab is allowed
                                         only to project members.
                                         `disabled' means that
                                         accessing security and
                                         complicance tab is disabled.
                                         `enabled' means that
                                         accessing security and
                                         complicance tab is enabled.
        choices: [private, disabled, enabled]
        default: null
        type: str

   service_desk_enabled  Enable Service Desk.
        default: null
        type: bool

   shared_runners_enabled  Enable shared runners for this project.
        default: null
        type: bool

   snippets_enabled  If creating snippets should be available or not.
        default: true
        type: bool

   squash_option  Squash commits when merging.
        choices: [never, always, default_off, default_on]
        default: null
        type: str

   state   Create or delete project.
           Possible values are present and absent.
        choices: [present, absent]
        default: present
        type: str

   topics  A topic or list of topics to be assigned to a project.
           It is compatible with old GitLab server releases (versions
           before 14, correspond to `tag_list').
        default: null
        elements: str
        type: list

   username  Used to create a personal project under a user's name.
        default: null
        type: str

   validate_certs  Whether or not to validate SSL certs when supplying
                   a HTTPS endpoint.
        default: true
        type: bool

   visibility  `private' Project access must be granted explicitly for
               each user.
               `internal' The project can be cloned by any logged in
               user.
               `public' The project can be cloned without any
               authentication.
        aliases: [visibility_level]
        choices: [private, internal, public]
        default: private
        type: str

   wiki_enabled  If an wiki for this project should be available or
                 not.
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

[1mREQUIREMENTS:[0m  python-gitlab python module, requests (Python
        library https://pypi.org/project/requests/)


[1mAUTHOR[0m: Werner Dijkerman (@dj-wasabi), Guillaume Martinez (@Lunik)

[1mEXAMPLES:[0m
- name: Create GitLab Project
  community.general.gitlab_project:
    api_url: https://gitlab.example.com/
    api_token: "{{ api_token }}"
    name: my_first_project
    group: "10481470"

- name: Delete GitLab Project
  community.general.gitlab_project:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    name: my_first_project
    state: absent
  delegate_to: localhost

- name: Create GitLab Project in group Ansible
  community.general.gitlab_project:
    api_url: https://gitlab.example.com/
    validate_certs: true
    api_username: dj-wasabi
    api_password: "MySecretPassword"
    name: my_first_project
    group: ansible
    issues_enabled: false
    merge_method: rebase_merge
    wiki_enabled: true
    snippets_enabled: true
    import_url: http://git.example.com/example/lab.git
    initialize_with_readme: true
    state: present
  delegate_to: localhost

- name: get the initial root password
  ansible.builtin.shell: |
    grep 'Password:' /etc/gitlab/initial_root_password | sed -e 's/Password\: \(.*\)/\1/'
  register: initial_root_password

- name: Create a GitLab Project using a username/password via oauth_token
  community.general.gitlab_project:
    api_url: https://gitlab.example.com/
    api_username: root
    api_password: "{{ initial_root_password }}"
    name: my_second_project
    group: "10481470"

[1mRETURN VALUES:[0m

   error   The error message returned by the GitLab API.
        returned: failed
        sample: '400: path is already in use'
        type: str

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

   project  API object.
        returned: always
        type: dict

   result  JSON-parsed response from the server.
        returned: always
        type: dict

