> MODULE [1mcommunity.general.pagerduty_change[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pagerduty_change.py)

  This module will let you create a PagerDuty change event each time
  the module is run.
  This is not an idempotent action and a new change event will be
  created each time it is run.

[1mOPTIONS[0m (red indicates it is required):

   environment  The environment name, typically `production',
                `staging', and so on.
        default: null
        type: str

   [1mintegration_key[0m  The integration key that identifies the service
                    the change was made to. This can be found by
                    adding an integration to a service in PagerDuty.
        type: str

   link_text  Descriptive text for a URL where more information about
              the deployment can be obtained.
        default: null
        type: str

   link_url  A URL where more information about the deployment can be
             obtained.
        default: null
        type: str

   repo    The URL of the project repository.
        default: null
        type: str

   revision  An identifier of the revision being deployed, typically a
             number or SHA from a version control system.
        default: null
        type: str

   source  The source of the change event.
        default: Ansible
        type: str

   [1msummary[0m  A short description of the change that occurred.
        type: str

   url     URL to submit the change event to.
        default: https://events.pagerduty.com/v2/change/enqueue
        type: str

   user    The name of the user or process that triggered this
           deployment.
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
        details:
        - Check mode simply does nothing except returning `changed=true' in case the `url'
          seems to be correct.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  PagerDuty integration key


[1mAUTHOR[0m: Adam Vaughan (@adamvaughan)

[1mEXAMPLES:[0m
- name: Track the deployment as a PagerDuty change event
  community.general.pagerduty_change:
    integration_key: abc123abc123abc123abc123abc123ab
    summary: The application was deployed

- name: Track the deployment as a PagerDuty change event with more details
  community.general.pagerduty_change:
    integration_key: abc123abc123abc123abc123abc123ab
    summary: The application was deployed
    source: Ansible Deploy
    user: ansible
    repo: github.com/ansible/ansible
    revision: '4.2'
    environment: production
    link_url: https://github.com/ansible-collections/community.general/pull/1269
    link_text: View changes on GitHub

