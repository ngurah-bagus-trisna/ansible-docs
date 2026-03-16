> MODULE [1mcommunity.general.jenkins_build_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jenkins_build_info.py)

  Get information about Jenkins builds with Jenkins REST API.

[1mOPTIONS[0m (red indicates it is required):

   build_number  An integer which specifies a build of a job.
                 If not specified the last build information will be
                 returned.
        default: null
        type: int

   [1mname[0m    Name of the Jenkins job to which the build belongs.
        type: str

   password  Password to authenticate with the Jenkins server.
        default: null
        type: str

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


[1mAUTHOR[0m: Juan Casanova (@juanmcasanova)

[1mEXAMPLES:[0m
- name: Get information about a jenkins build using basic authentication
  community.general.jenkins_build_info:
    name: "test-check"
    build_number: 1
    user: admin
    password: asdfg
    url: http://localhost:8080

- name: Get information about a jenkins build anonymously
  community.general.jenkins_build_info:
    name: "stop-check"
    build_number: 3
    url: http://localhost:8080

- name: Get information about a jenkins build using token authentication
  community.general.jenkins_build_info:
    name: "delete-experiment"
    build_number: 30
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

