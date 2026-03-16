> MODULE [1mcommunity.general.bitbucket_pipeline_key_pair[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bitbucket_pipeline_key_pair.py)

  Manages Bitbucket pipeline SSH key pair.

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

   password  The App password.
             If not set the environment variable `BITBUCKET_PASSWORD'
             will be used.
        default: null
        type: str

   private_key  The private key.
        default: null
        type: str

   public_key  The public key.
        default: null
        type: str

   [1mrepository[0m  The repository name.
        type: str

   [1mstate[0m   Indicates desired state of the key pair.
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
- name: Create or update SSH key pair
  community.general.bitbucket_pipeline_key_pair:
    repository: 'bitbucket-repo'
    workspace: bitbucket_workspace
    public_key: '{{lookup("file", "bitbucket.pub") }}'
    private_key: '{{lookup("file", "bitbucket") }}'
    state: present

- name: Remove SSH key pair
  community.general.bitbucket_pipeline_key_pair:
    repository: bitbucket-repo
    workspace: bitbucket_workspace
    state: absent

