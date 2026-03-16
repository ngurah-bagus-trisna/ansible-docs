> MODULE [1mcommunity.general.taiga_issue[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/taiga_issue.py)

  Creates/deletes an issue in a Taiga Project Management Platform
  (https://taiga.io).
  An issue is identified by the combination of project, issue subject
  and issue type.
  This module implements the creation or deletion of issues (not the
  update).

[1mOPTIONS[0m (red indicates it is required):

   attachment  Path to a file to be attached to the issue.
        default: null
        type: path

   attachment_description  A string describing the file to be attached
                           to the issue.
        default: ''
        type: str

   description  The issue description.
        default: ''
        type: str

   [1missue_type[0m  The issue type. Must exist previously.
        type: str

   priority  The issue priority. Must exist previously.
        default: Normal
        type: str

   [1mproject[0m  Name of the project containing the issue. Must exist
            previously.
        type: str

   severity  The issue severity. Must exist previously.
        default: Normal
        type: str

   state   Whether the issue should be present or not.
        choices: [present, absent]
        default: present
        type: str

   status  The issue status. Must exist previously.
        default: New
        type: str

   [1msubject[0m  The issue subject.
        type: str

   tags    A lists of tags to be assigned to the issue.
        default: []
        elements: str
        type: list

   taiga_host  The hostname of the Taiga instance.
        default: https://api.taiga.io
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

[1mNOTES:[0m
      * The authentication is achieved either by the environment
        variable `TAIGA_TOKEN' or by the pair of environment
        variables `TAIGA_USERNAME' and `TAIGA_PASSWORD'.

[1mREQUIREMENTS:[0m  python-taiga


[1mAUTHOR[0m: Alejandro Guirao (@lekum)

[1mEXAMPLES:[0m
- name: Create an issue in the my hosted Taiga environment and attach an error log
  community.general.taiga_issue:
    taiga_host: https://mytaigahost.example.com
    project: myproject
    subject: An error has been found
    issue_type: Bug
    priority: High
    status: New
    severity: Important
    description: An error has been found. Please check the attached error log for details.
    attachment: /path/to/error.log
    attachment_description: Error log file
    tags:
      - Error
      - Needs manual check
    state: present

- name: Deletes the previously created issue
  community.general.taiga_issue:
    taiga_host: https://mytaigahost.example.com
    project: myproject
    subject: An error has been found
    issue_type: Bug
    state: absent

