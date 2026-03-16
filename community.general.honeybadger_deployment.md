> MODULE [1mcommunity.general.honeybadger_deployment[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/honeybadger_deployment.py)

  Notify Honeybadger.io about app deployments (see
  http://docs.honeybadger.io/article/188-deployment-tracking).

[1mOPTIONS[0m (red indicates it is required):

   [1menvironment[0m  The environment name, typically `production',
                `staging', and so on.
        type: str

   repo    URL of the project repository.
        default: null
        type: str

   revision  A hash, number, tag, or other identifier showing what
             revision was deployed.
        default: null
        type: str

   [1mtoken[0m   API token.
        type: str

   url     Optional URL to submit the notification to.
        default: https://api.honeybadger.io/v1/deploys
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

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Benjamin Curtis (@stympy)

[1mEXAMPLES:[0m
- name: Notify Honeybadger.io about an app deployment
  community.general.honeybadger_deployment:
    token: AAAAAA
    environment: staging
    user: ansible
    revision: b6826b8
    repo: 'git@github.com:user/repo.git'

