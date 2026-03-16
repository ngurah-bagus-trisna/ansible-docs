> MODULE [1mcommunity.general.newrelic_deployment[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/newrelic_deployment.py)

  Notify New Relic about app deployments (see
  https://docs.newrelic.com/docs/apm/new-relic-apm/maintenance/record-monitor-deployments/).

[1mOPTIONS[0m (red indicates it is required):

   app_name  The value of `app_name' in the `newrelic.yml' file used
             by the application.
             One of `app_name' or `application_id' is required.
        default: null
        type: str

   app_name_exact_match  If this flag is set to `true' then the
                         application ID lookup by name would only work
                         for an exact match. If set to `false' it
                         returns the first result.
        default: false
        type: bool

   application_id  The application ID found in the metadata of the
                   application in APM.
                   One of `app_name' or `application_id' is required.
        default: null
        type: str

   changelog  A list of changes for this deployment.
        default: null
        type: str

   description  Text annotation for the deployment - notes for you.
        default: null
        type: str

   [1mrevision[0m  A revision number (for example, git commit SHA).
        type: str

   [1mtoken[0m   API token to place in the Api-Key header.
        type: str

   user    The name of the user/process that triggered this
           deployment.
        default: null
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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

[1mAUTHOR[0m: Matt Coddington (@mcodd)

[1mEXAMPLES:[0m
- name: Notify New Relic about an app deployment
  community.general.newrelic_deployment:
    token: AAAAAA
    app_name: myapp
    user: ansible deployment
    revision: '1.0'

