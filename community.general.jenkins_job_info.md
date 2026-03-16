> MODULE [1mcommunity.general.jenkins_job_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jenkins_job_info.py)

  This module can be used to query information about which Jenkins
  jobs which already exists.

[1mOPTIONS[0m (red indicates it is required):

   color   Only fetch jobs with the given status color.
        default: null
        type: str

   glob    A shell glob of Jenkins job names to fetch information
           about.
        default: null
        type: str

   name    Exact name of the Jenkins job to fetch information about.
        default: null
        type: str

   password  Password to authenticate with the Jenkins server.
             This is mutually exclusive with `token'.
        default: null
        type: str

   token   API token used to authenticate with the Jenkins server.
           This is mutually exclusive with `password'.
        default: null
        type: str

   url     URL where the Jenkins server is accessible.
        default: http://localhost:8080
        type: str

   user    User to authenticate with the Jenkins server.
        default: null
        type: str

   validate_certs  If set to `false', the SSL certificates will not be
                   validated.
                   This should only set to `false' used on personally
                   controlled sites using self-signed certificates.
        default: true
        type: bool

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

[1mREQUIREMENTS:[0m  python-jenkins >= 0.4.12


[1mAUTHOR[0m: Chris St. Pierre (@stpierre)

[1mEXAMPLES:[0m
# Get all Jenkins jobs anonymously
- community.general.jenkins_job_info:
    user: admin
  register: my_jenkins_job_info

# Get all Jenkins jobs using basic auth
- community.general.jenkins_job_info:
    user: admin
    password: hunter2
  register: my_jenkins_job_info

# Get all Jenkins jobs using the token
- community.general.jenkins_job_info:
    user: admin
    token: abcdefghijklmnop
  register: my_jenkins_job_info

# Get info about a single job using basic auth
- community.general.jenkins_job_info:
    name: some-job-name
    user: admin
    password: hunter2
  register: my_jenkins_job_info

# Get info about a single job in a folder using basic auth
- community.general.jenkins_job_info:
    name: some-folder-name/some-job-name
    user: admin
    password: hunter2
  register: my_jenkins_job_info

# Get info about jobs matching a shell glob using basic auth
- community.general.jenkins_job_info:
    glob: some-job-*
    user: admin
    password: hunter2
  register: my_jenkins_job_info

# Get info about all failing jobs using basic auth
- community.general.jenkins_job_info:
    color: red
    user: admin
    password: hunter2
  register: my_jenkins_job_info

# Get info about passing jobs matching a shell glob using basic auth
- community.general.jenkins_job_info:
    name: some-job-*
    color: blue
    user: admin
    password: hunter2
  register: my_jenkins_job_info

- name: Get the info from custom URL with token and validate_certs=False
  community.general.jenkins_job_info:
    user: admin
    token: 126df5c60d66c66e3b75b11104a16a8a
    url: https://jenkins.example.com
  register: my_jenkins_job_info

[1mRETURN VALUES:[0m

   jobs    All jobs found matching the specified criteria.
        returned: success
        sample: [{color: blue, fullname: test-folder/test-job, name: test-job, url: 'http://localhost:8080/job/test-job/'}]
        type: list

