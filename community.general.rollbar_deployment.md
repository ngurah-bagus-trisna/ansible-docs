> MODULE [1mcommunity.general.rollbar_deployment[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rollbar_deployment.py)

  Notify Rollbar about app deployments (see
  https://rollbar.com/docs/deploys_other/).

[1mOPTIONS[0m (red indicates it is required):

   comment  Deploy comment (for example what is being deployed).
        default: null
        type: str

   [1menvironment[0m  Name of the environment being deployed, for example
                `production'.
        type: str

   [1mrevision[0m  Revision number/sha being deployed.
        type: str

   rollbar_user  Rollbar username of the user who deployed.
        default: null
        type: str

   [1mtoken[0m   Your project access token.
        type: str

   url     Optional URL to submit the notification to.
        default: https://api.rollbar.com/api/1/deploy/
        type: str

   user    User who deployed.
        default: null
        type: str

   validate_certs  If `false', SSL certificates for the target URL
                   will not be validated. This should only be used on
                   personally controlled sites using self-signed
                   certificates.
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

[1mAUTHOR[0m: Max Riveiro (@kavu)

[1mEXAMPLES:[0m
- name: Rollbar deployment notification
  community.general.rollbar_deployment:
  token: AAAAAA
  environment: staging
  user: ansible
  revision: '4.2'
  rollbar_user: admin
  comment: Test Deploy

- name: Notify rollbar about current git revision deployment by current user
  community.general.rollbar_deployment:
  token: "{{ rollbar_access_token }}"
  environment: production
  revision: "{{ lookup('pipe', 'git rev-parse HEAD') }}"
  user: "{{ lookup('env', 'USER') }}"

