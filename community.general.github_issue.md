> MODULE [1mcommunity.general.github_issue[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/github_issue.py)

  View GitHub issue for a given repository and organization.

[1mOPTIONS[0m (red indicates it is required):

   action  Get various details about issue depending upon action
           specified.
        choices: [get_status]
        default: get_status
        type: str

   [1missue[0m   Issue number for which information is required.
        type: int

   [1morganization[0m  Name of the GitHub organization in which the
                 repository is hosted.
        type: str

   [1mrepo[0m    Name of repository from which issue needs to be retrieved.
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

[1mAUTHOR[0m: Abhijeet Kasurde (@Akasurde)

[1mEXAMPLES:[0m
- name: Check if GitHub issue is closed or not
  community.general.github_issue:
    organization: ansible
    repo: ansible
    issue: 23642
    action: get_status
  register: r

- name: Take action depending upon issue status
  ansible.builtin.debug:
    msg: Do something when issue 23642 is open
  when: r.issue_status == 'open'

[1mRETURN VALUES:[0m

   issue_status  State of the GitHub issue.
        returned: success
        sample: open, closed
        type: str

