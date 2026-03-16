> MODULE [1mcommunity.general.heroku_collaborator[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/heroku_collaborator.py)

  Manages collaborators for Heroku apps.
  If set to `present' and heroku user is already collaborator, then do
  nothing.
  If set to `present' and heroku user is not collaborator, then add
  user to app.
  If set to `absent' and heroku user is collaborator, then delete user
  from app.

[1mOPTIONS[0m (red indicates it is required):

   api_key  Heroku API key.
        default: null
        type: str

   [1mapps[0m    List of Heroku App names.
        elements: str
        type: list

   state   Create or remove the heroku collaborator.
        choices: [present, absent]
        default: present
        type: str

   suppress_invitation  Suppress email invitation when creating
                        collaborator.
        default: false
        type: bool

   [1muser[0m    User ID or e-mail.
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
      * `HEROKU_API_KEY' and `TF_VAR_HEROKU_API_KEY' environment
        variables can be used instead setting `api_key'.
      * If you use `check_mode', you can also pass the `-v' flag
        to see affected apps in `msg', for example
        `["heroku-example-app"]'.

[1mREQUIREMENTS:[0m  heroku3


[1mAUTHOR[0m: Marcel Arns (@marns93)

[1mEXAMPLES:[0m
- name: Create a heroku collaborator
  community.general.heroku_collaborator:
    api_key: YOUR_API_KEY
    user: max.mustermann@example.com
    apps: heroku-example-app
    state: present

- name: An example of using the module in loop
  community.general.heroku_collaborator:
    api_key: YOUR_API_KEY
    user: '{{ item.user }}'
    apps: '{{ item.apps | default(apps) }}'
    suppress_invitation: '{{ item.suppress_invitation | default(suppress_invitation) }}'
    state: '{{ item.state | default("present") }}'
  with_items:
    - {user: 'a.b@example.com'}
    - {state: 'absent', user: 'b.c@example.com', suppress_invitation: false}
    - {user: 'x.y@example.com', apps: ["heroku-example-app"]}

