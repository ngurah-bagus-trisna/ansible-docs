> MODULE [1mcommunity.general.pagerduty[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pagerduty.py)

  This module will let you create PagerDuty maintenance windows.

[1mOPTIONS[0m (red indicates it is required):

   desc    Short description of maintenance window.
        default: Created by Ansible
        type: str

   hours   Length of maintenance window in hours.
        default: '1'
        type: str

   minutes  Maintenance window in minutes (this is added to the
            hours).
        default: '0'
        type: str

   name    PagerDuty unique subdomain. Obsolete. It is not used with
           PagerDuty REST v2 API.
        default: null
        type: str

   requester_id  ID of user making the request. Only needed when
                 creating a maintenance_window.
        default: null
        type: str

   service  A comma separated list of PagerDuty service IDs.
        aliases: [services]
        default: null
        elements: str
        type: list

   [1mstate[0m   Create a maintenance window or get a list of ongoing
           windows.
        choices: [running, started, ongoing, absent]
        type: str

   [1mtoken[0m   A pagerduty token, generated on the pagerduty site. It is
           used for authorization.
        type: str

   user    PagerDuty user ID. Obsolete. Please, use `token' for
           authorization.
        default: null
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

   window_id  ID of maintenance window. Only needed when absent a
              maintenance_window.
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

[1mREQUIREMENTS:[0m  PagerDuty API access


[1mAUTHOR[0m: Andrew Newdigate (@suprememoocow), Dylan Silva (@thaumos), Justin Johns (!UNKNOWN), Bruce Pennypacker (@bpennypacker)

[1mEXAMPLES:[0m
- name: List ongoing maintenance windows using a token
  community.general.pagerduty:
    name: companyabc
    token: xxxxxxxxxxxxxx
    state: ongoing

- name: Create a 1 hour maintenance window for service FOO123
  community.general.pagerduty:
    name: companyabc
    user: example@example.com
    token: yourtoken
    state: running
    service: FOO123

- name: Create a 5 minute maintenance window for service FOO123
  community.general.pagerduty:
    name: companyabc
    token: xxxxxxxxxxxxxx
    hours: 0
    minutes: 5
    state: running
    service: FOO123


- name: Create a 4 hour maintenance window for service FOO123 with the description "deployment"
  community.general.pagerduty:
    name: companyabc
    user: example@example.com
    state: running
    service: FOO123
    hours: 4
    desc: deployment
  register: pd_window

- name: Delete the previous maintenance window
  community.general.pagerduty:
    name: companyabc
    user: example@example.com
    state: absent
    window_id: '{{ pd_window.result.maintenance_window.id }}'

# Delete a maintenance window from a separate playbook than its creation,
# and if it is the only existing maintenance window
- name: Check
  community.general.pagerduty:
    requester_id: XXXXXXX
    token: yourtoken
    state: ongoing
  register: pd_window

- name: Delete
  community.general.pagerduty:
    requester_id: XXXXXXX
    token: yourtoken
    state: absent
    window_id: "{{ pd_window.result.maintenance_windows[0].id }}"

