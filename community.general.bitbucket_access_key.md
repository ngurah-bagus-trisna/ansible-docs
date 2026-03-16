> MODULE [1mcommunity.general.bitbucket_access_key[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bitbucket_access_key.py)

  Manages Bitbucket repository access keys (also called deploy keys).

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

   key     The SSH public key.
        default: null
        type: str

   [1mlabel[0m   The key label.
        type: str

   password  The App password.
             If not set the environment variable `BITBUCKET_PASSWORD'
             will be used.
        default: null
        type: str

   [1mrepository[0m  The repository name.
        type: str

   [1mstate[0m   Indicates desired state of the access key.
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
      * Bitbucket OAuth consumer or App password should have
        permissions to read and administrate account
        repositories.
      * Check mode is supported.
      * Bitbucket OAuth consumer key and secret can be obtained
        from Bitbucket profile -> Settings -> Access Management
        -> OAuth.
      * Bitbucket App password can be created from Bitbucket
        profile -> Personal Settings -> App passwords.
      * If both OAuth and Basic Auth credentials are passed,
        OAuth credentials take precedence.

[1mAUTHOR[0m: Evgeniy Krysanov (@catcombo)

[1mEXAMPLES:[0m
- name: Create access key
  community.general.bitbucket_access_key:
    repository: 'bitbucket-repo'
    workspace: bitbucket_workspace
    key: '{{lookup("file", "bitbucket.pub") }}'
    label: 'Bitbucket'
    state: present

- name: Delete access key
  community.general.bitbucket_access_key:
    repository: bitbucket-repo
    workspace: bitbucket_workspace
    label: Bitbucket
    state: absent

