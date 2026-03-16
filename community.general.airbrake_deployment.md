> MODULE [1mcommunity.general.airbrake_deployment[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/airbrake_deployment.py)

  Notify airbrake about app deployments (see
  https://airbrake.io/docs/api/#deploys-v4).

[1mOPTIONS[0m (red indicates it is required):

   [1menvironment[0m  The airbrake environment name, typically
                v(production), `staging', and so on.
        type: str

   [1mproject_id[0m  Airbrake PROJECT_ID.
        type: str

   [1mproject_key[0m  Airbrake PROJECT_KEY.
        type: str

   repo    URL of the project repository.
        default: null
        type: str

   revision  A hash, number, tag, or other identifier showing what
             revision from version control was deployed.
        default: null
        type: str

   url     Optional URL to submit the notification to. Use to send
           notifications to Airbrake-compliant tools like Errbit.
        default: https://api.airbrake.io/api/v4/projects/
        type: str

   user    The username of the person doing the deployment.
        default: null
        type: str

   validate_certs  If `false', SSL certificates for the target URL
                   will not be validated. This should only be used on
                   personally controlled sites using self-signed
                   certificates.
        default: true
        type: bool

   version  A string identifying what version was deployed.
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

[1mAUTHOR[0m: Bruce Pennypacker (@bpennypacker), Patrick Humpal (@phumpal)

[1mEXAMPLES:[0m
- name: Notify airbrake about an app deployment
  community.general.airbrake_deployment:
    project_id: '12345'
    project_key: 'AAAAAA'
    environment: staging
    user: ansible
    revision: '4.2'

- name: Notify airbrake about an app deployment, using git hash as revision
  community.general.airbrake_deployment:
    project_id: '12345'
    project_key: 'AAAAAA'
    environment: staging
    user: ansible
    revision: 'e54dd3a01f2c421b558ef33b5f79db936e2dcf15'
    version: '0.2.0'

