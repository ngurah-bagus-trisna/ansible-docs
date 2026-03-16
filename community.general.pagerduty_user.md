> MODULE [1mcommunity.general.pagerduty_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pagerduty_user.py)

  This module manages the creation/removal of a user account on
  PagerDuty.

[1mOPTIONS[0m (red indicates it is required):

   [1maccess_token[0m  An API access token to authenticate with the
                 PagerDuty REST API.
        type: str

   [1mpd_email[0m  The user's email address.
             `pd_email' is the unique identifier used and cannot be
             updated using this module.
        type: str

   pd_role  The user's role.
        choices: [global_admin, manager, responder, observer, stakeholder, limited_stakeholder, restricted_access]
        default: responder
        type: str

   pd_teams  The teams to which the user belongs.
             Required if `state=present'.
        default: null
        elements: str
        type: list

   [1mpd_user[0m  Name of the user in PagerDuty.
        type: str

   state   State of the user.
           On `present', it creates a user if the user does not exist.
           On `absent', it removes a user if the account exists.
        choices: [present, absent]
        default: present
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

[1mREQUIREMENTS:[0m  pdpyras python module = 4.1.1, PagerDuty API Access


[1mAUTHOR[0m: Zainab Alsaffar (@zanssa)

[1mEXAMPLES:[0m
- name: Create a user account on PagerDuty
  community.general.pagerduty_user:
    access_token: 'Your_Access_token'
    pd_user: user_full_name
    pd_email: user_email
    pd_role: user_pd_role
    pd_teams: user_pd_teams
    state: "present"

- name: Remove a user account from PagerDuty
  community.general.pagerduty_user:
    access_token: 'Your_Access_token'
    pd_user: user_full_name
    pd_email: user_email
    state: "absent"

