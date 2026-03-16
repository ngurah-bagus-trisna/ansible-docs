> MODULE [1mcommunity.general.jenkins_build[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jenkins_build.py)

  Manage Jenkins builds with Jenkins REST API.

[1mOPTIONS[0m (red indicates it is required):

   args    A list of parameters to pass to the build.
        default: null
        type: dict

   build_number  An integer which specifies a build of a job. Is
                 required to remove a build from the queue.
        default: null
        type: int

   detach  Enable detached mode to not wait for the build end.
        default: false
        type: bool

   [1mname[0m    Name of the Jenkins job to build.
        type: str

   password  Password to authenticate with the Jenkins server.
        default: null
        type: str

   state   Attribute that specifies if the build is to be created,
           deleted or stopped.
           The `stopped' state has been added in community.general
           3.3.0.
        choices: [present, absent, stopped]
        default: present
        type: str

   time_between_checks  Time in seconds to wait between requests to
                        the Jenkins server.
                        This times must be higher than the configured
                        quiet time for the job.
        default: 10
        type: int

   token   API token used to authenticate with the Jenkins server.
        default: null
        type: str

   url     URL of the Jenkins server.
        default: http://localhost:8080
        type: str

   user    User to authenticate with the Jenkins server.
        default: null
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

[1mREQUIREMENTS:[0m  python-jenkins >= 0.4.12


[1mAUTHOR[0m: Brett Milford (@brettmilford), Tong He (@unnecessary-username), Juan Casanova (@juanmcasanova)

[1mEXAMPLES:[0m
- name: Create a jenkins build using basic authentication
  community.general.jenkins_build:
    name: "test-check"
    args:
      cloud: "test"
      availability_zone: "test_az"
    state: present
    user: admin
    password: asdfg
    url: http://localhost:8080

- name: Stop a running jenkins build anonymously
  community.general.jenkins_build:
    name: "stop-check"
    build_number: 3
    state: stopped
    url: http://localhost:8080

- name: Delete a jenkins build using token authentication
  community.general.jenkins_build:
    name: "delete-experiment"
    build_number: 30
    state: absent
    user: Jenkins
    token: abcdefghijklmnopqrstuvwxyz123456
    url: http://localhost:8080

[1mRETURN VALUES:[0m

   build_info  Build info of the jenkins job.
        returned: success
        type: dict

   name    Name of the jenkins job.
        returned: success
        sample: test-job
        type: str

   state   State of the jenkins job.
        returned: success
        sample: present
        type: str

   url     URL to connect to the Jenkins server.
        returned: success
        sample: https://jenkins.mydomain.com
        type: str

   user    User used for authentication.
        returned: success
        sample: admin
        type: str

