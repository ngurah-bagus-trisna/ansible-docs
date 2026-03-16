> MODULE [1mcommunity.general.gitlab_milestone[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_milestone.py)

  When a milestone does not exist, it will be created.
  When a milestone does exist, its value will be updated when the
  values are different.
  Milestones can be purged.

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

   group   The path of the group. Either this or `project' is
           required.
        default: null
        type: str

   milestones  A list of dictionaries that represents gitlab project's
               or group's milestones.
        default: []
        elements: dict
        type: list
        suboptions:

           description  Milestone's description.
          default: null
          type: str

           due_date  Milestone due date in YYYY-MM-DD format.
          default: null
          type: str

           start_date  Milestone start date in YYYY-MM-DD format.
          default: null
          type: str

           [1mtitle[0m  The name of the milestone.
          type: str

   project  The path and name of the project. Either this or `group'
            is required.
        default: null
        type: str

   purge   When set to `true', delete all milestone which are not
           mentioned in the task.
        default: false
        type: bool

   state   Create or delete milestone.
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

[1mREQUIREMENTS:[0m  python-gitlab python module, requests (Python
        library https://pypi.org/project/requests/)


[1mAUTHOR[0m: Gabriele Pongelli (@gpongelli)

[1mEXAMPLES:[0m
# same project's task can be executed for group
- name: Create one milestone
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    milestones:
      - title: milestone_one
        start_date: "2024-01-04"
    state: present

- name: Create many group milestones
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    group: "group1"
    milestones:
      - title: milestone_one
        start_date: "2024-01-04"
        description: this is a milestone
        due_date: "2024-02-04"
      - title: milestone_two
    state: present

- name: Create many project milestones
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    milestones:
      - title: milestone_one
        start_date: "2024-01-04"
        description: this is a milestone
        due_date: "2024-02-04"
      - title: milestone_two
    state: present

- name: Set or update some milestones
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    milestones:
      - title: milestone_one
        start_date: "2024-05-04"
    state: present

- name: Add milestone in check mode
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    milestones:
      - title: milestone_one
        start_date: "2024-05-04"
    check_mode: true

- name: Delete milestone
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    milestones:
      - title: milestone_one
    state: absent

- name: Purge all milestones
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    purge: true

- name: Delete many milestones
  community.general.gitlab_milestone:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    state: absent
    milestones:
      - title: milestone-abc123
      - title: milestone-two

[1mRETURN VALUES:[0m

   milestones  Four lists of the milestones which were added, updated,
               removed or exist.
        returned: success
        type: dict
        contains:

           added  A list of milestones which were created.
          returned: always
          sample: [abcd, milestone-one]
          type: list

           removed  A list of milestones which were deleted.
          returned: always
          sample: [defg, new-milestone]
          type: list

           untouched  A list of milestones which exist.
          returned: always
          sample: [defg, new-milestone]
          type: list

           updated  A list pre-existing milestones whose values have
                    been set.
          returned: always
          sample: [defg, new-milestone]
          type: list

   milestones_obj  API object.
        returned: success
        type: dict

