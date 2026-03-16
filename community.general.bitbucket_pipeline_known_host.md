> MODULE [1mcommunity.general.bitbucket_pipeline_known_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bitbucket_pipeline_known_host.py)

  Manages Bitbucket pipeline known hosts under the "SSH Keys" menu.
  The host fingerprint will be retrieved automatically, but in case of
  an error, one can use `key' field to specify it manually.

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

   key     The public key.
        default: null
        type: str

   [1mname[0m    The FQDN of the known host.
        type: str

   password  The App password.
             If not set the environment variable `BITBUCKET_PASSWORD'
             will be used.
        default: null
        type: str

   [1mrepository[0m  The repository name.
        type: str

   [1mstate[0m   Indicates desired state of the record.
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

[1mREQUIREMENTS:[0m  paramiko


[1mAUTHOR[0m: Evgeniy Krysanov (@catcombo)

[1mEXAMPLES:[0m
- name: Create known hosts from the list
  community.general.bitbucket_pipeline_known_host:
    repository: 'bitbucket-repo'
    workspace: bitbucket_workspace
    name: '{{ item }}'
    state: present
  with_items:
    - bitbucket.org
    - example.com

- name: Remove known host
  community.general.bitbucket_pipeline_known_host:
    repository: bitbucket-repo
    workspace: bitbucket_workspace
    name: bitbucket.org
    state: absent

- name: Specify public key file
  community.general.bitbucket_pipeline_known_host:
    repository: bitbucket-repo
    workspace: bitbucket_workspace
    name: bitbucket.org
    key: '{{lookup("file", "bitbucket.pub") }}'
    state: absent

