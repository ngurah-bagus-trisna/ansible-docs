> MODULE [1mcommunity.general.bitbucket_pipeline_variable[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bitbucket_pipeline_variable.py)

  Manages Bitbucket pipeline variables.

[1mOPTIONS[0m (red indicates it is required):

   client_id  The OAuth consumer key.
              If not set the environment variable
              `BITBUCKET_CLIENT_ID' will be used.
        default: null
        type: str

   client_secret  The OAuth consumer secret.
                  If not set the environment variable
                  `BITBUCKET_CLIENT_SECRET' will be used.
        default: null
        type: str

   [1mname[0m    The pipeline variable name.
        type: str

   password  The App password.
             If not set the environment variable `BITBUCKET_PASSWORD'
             will be used.
        default: null
        type: str

   [1mrepository[0m  The repository name.
        type: str

   secured  Whether to encrypt the variable value.
        default: false
        type: bool

   [1mstate[0m   Indicates desired state of the variable.
        choices: [absent, present]
        type: str

   user    The username.
           If not set the environment variable `BITBUCKET_USERNAME'
           will be used.
           `username' is an alias of `user' since community.general
           6.0.0. It was an alias of `workspace' before.
        aliases: [username]
        default: null
        type: str

   value   The pipeline variable value.
        default: null
        type: str

   [1mworkspace[0m  The repository owner.
              [1mNote:[0m `username' used to be an alias of this
              option. Since community.general 6.0.0 it is an alias of
              `user'.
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
      * Check mode is supported.
      * For secured values return parameter `changed' is always
        `true'.
      * Bitbucket OAuth consumer key and secret can be obtained
        from Bitbucket profile -> Settings -> Access Management
        -> OAuth.
      * Bitbucket App password can be created from Bitbucket
        profile -> Personal Settings -> App passwords.
      * If both OAuth and Basic Auth credentials are passed,
        OAuth credentials take precedence.

[1mAUTHOR[0m: Evgeniy Krysanov (@catcombo)

[1mEXAMPLES:[0m
- name: Create or update pipeline variables from the list
  community.general.bitbucket_pipeline_variable:
    repository: 'bitbucket-repo'
    workspace: bitbucket_workspace
    name: '{{ item.name }}'
    value: '{{ item.value }}'
    secured: '{{ item.secured }}'
    state: present
  with_items:
    - {name: AWS_ACCESS_KEY, value: ABCD1234, secured: false}
    - {name: AWS_SECRET, value: qwe789poi123vbn0, secured: true}

- name: Remove pipeline variable
  community.general.bitbucket_pipeline_variable:
    repository: bitbucket-repo
    workspace: bitbucket_workspace
    name: AWS_ACCESS_KEY
    state: absent

