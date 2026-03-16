> MODULE [1mcommunity.general.jenkins_job[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jenkins_job.py)

  Manage Jenkins jobs by using Jenkins REST API.

[1mOPTIONS[0m (red indicates it is required):

   config  Config in XML format.
           Required if job does not yet exist.
           Mutually exclusive with `enabled'.
           Considered if `state=present'.
        default: null
        type: str

   enabled  Whether the job should be enabled or disabled.
            Mutually exclusive with `config'.
            Considered if `state=present'.
        default: null
        type: bool

   [1mname[0m    Name of the Jenkins job.
        type: str

   password  Password to authenticate with the Jenkins server.
        default: null
        type: str

   state   Attribute that specifies if the job has to be created or
           deleted.
        choices: [present, absent]
        default: present
        type: str

   token   API token used to authenticate alternatively to password.
        default: null
        type: str

   url     URL where the Jenkins server is accessible.
        default: http://localhost:8080
        type: str

   user    User to authenticate with the Jenkins server.
        default: null
        type: str

   validate_certs  If set to `false', the SSL certificates will not be
                   validated. This should only set to `false' used on
                   personally controlled sites using self-signed
                   certificates as it avoids verifying the source
                   site.
                   The `python-jenkins' library only handles this by
                   using the environment variable `PYTHONHTTPSVERIFY'.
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
        support: full

[1mREQUIREMENTS:[0m  python-jenkins >= 0.4.12


[1mAUTHOR[0m: Sergio Millan Rodriguez (@sermilrod)

[1mEXAMPLES:[0m
- name: Create a jenkins job using basic authentication
  community.general.jenkins_job:
    config: "{{ lookup('file', 'templates/test.xml') }}"
    name: test
    password: admin
    url: http://localhost:8080
    user: admin

- name: Create a jenkins job using the token
  community.general.jenkins_job:
    config: "{{ lookup('template', 'templates/test.xml.j2') }}"
    name: test
    token: asdfasfasfasdfasdfadfasfasdfasdfc
    url: http://localhost:8080
    user: admin

- name: Delete a jenkins job using basic authentication
  community.general.jenkins_job:
    name: test
    password: admin
    state: absent
    url: http://localhost:8080
    user: admin

- name: Delete a jenkins job using the token
  community.general.jenkins_job:
    name: test
    token: asdfasfasfasdfasdfadfasfasdfasdfc
    state: absent
    url: http://localhost:8080
    user: admin

- name: Disable a jenkins job using basic authentication
  community.general.jenkins_job:
    name: test
    password: admin
    enabled: false
    url: http://localhost:8080
    user: admin

- name: Disable a jenkins job using the token
  community.general.jenkins_job:
    name: test
    token: asdfasfasfasdfasdfadfasfasdfasdfc
    enabled: false
    url: http://localhost:8080
    user: admin

[1mRETURN VALUES:[0m

   enabled  Whether the jenkins job is enabled or not.
        returned: success
        sample: true
        type: bool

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

