> MODULE [1mcommunity.general.gitlab_label[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_label.py)

  When a label does not exist, it will be created.
  When a label does exist, its value will be updated when the values
  are different.
  Labels can be purged.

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

   labels  A list of dictionaries that represents gitlab project's or
           group's labels.
        default: []
        elements: dict
        type: list
        suboptions:

           color  The color of the label.
                  Required when `state=present'.
          default: null
          type: str

           description  Label's description.
          default: null
          type: str

           [1mname[0m  The name of the label.
          type: str

           new_name  Optional field to change label's name.
          default: null
          type: str

           priority  Integer value to give priority to the label.
          default: null
          type: int

   project  The path and name of the project. Either this or `group'
            is required.
        default: null
        type: str

   purge   When set to `true', delete all labels which are not
           mentioned in the task.
        default: false
        type: bool

   state   Create or delete project or group label.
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
- name: Create one Label
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    labels:
      - name: label_one
        color: "#123456"
    state: present

- name: Create many group labels
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    group: "group1"
    labels:
      - name: label_one
        color: "#123456"
        description: this is a label
        priority: 20
      - name: label_two
        color: "#554422"
    state: present

- name: Create many project labels
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    labels:
      - name: label_one
        color: "#123456"
        description: this is a label
        priority: 20
      - name: label_two
        color: "#554422"
    state: present

- name: Set or update some labels
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    labels:
      - name: label_one
        color: "#224488"
    state: present

- name: Add label in check mode
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    labels:
      - name: label_one
        color: "#224488"
    check_mode: true

- name: Delete Label
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    labels:
      - name: label_one
    state: absent

- name: Change Label name
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    labels:
      - name: label_one
        new_name: label_two
    state: absent

- name: Purge all labels
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    purge: true

- name: Delete many labels
  community.general.gitlab_label:
    api_url: https://gitlab.com
    api_token: secret_access_token
    project: "group1/project1"
    state: absent
    labels:
      - name: label-abc123
      - name: label-two

[1mRETURN VALUES:[0m

   labels  Four lists of the labels which were added, updated, removed
           or exist.
        returned: success
        type: dict
        contains:

           added  A list of labels which were created.
          returned: always
          sample: [abcd, label-one]
          type: list

           removed  A list of labels which were deleted.
          returned: always
          sample: [defg, new-label]
          type: list

           untouched  A list of labels which exist.
          returned: always
          sample: [defg, new-label]
          type: list

           updated  A list pre-existing labels whose values have been
                    set.
          returned: always
          sample: [defg, new-label]
          type: list

   labels_obj  API object.
        returned: success
        type: dict

