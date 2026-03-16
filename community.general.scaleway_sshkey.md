> MODULE [1mcommunity.general.scaleway_sshkey[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/scaleway_sshkey.py)

  This module manages SSH keys on Scaleway account
  (https://developer.scaleway.com).

[1mOPTIONS[0m (red indicates it is required):

   api_timeout  HTTP timeout to Scaleway API in seconds.
        aliases: [timeout]
        default: 30
        type: int

   [1mapi_token[0m  Scaleway OAuth token.
        aliases: [oauth_token]
        type: str

   api_url  Scaleway API URL.
        aliases: [base_url]
        default: https://account.scaleway.com
        type: str

   query_parameters  List of parameters passed to the query string.
        default: {}
        type: dict

   [1mssh_pub_key[0m  The public SSH key as a string to add.
        type: str

   state   Indicate desired state of the SSH key.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  Validate SSL certs of the Scaleway API.
        default: true
        type: bool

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
      * Also see the API documentation on
        https://developer.scaleway.com/.
      * If `api_token' is not set within the module, the
        following environment variables can be used in
        decreasing order of precedence `SCW_TOKEN',
        `SCW_API_KEY', `SCW_OAUTH_TOKEN' or `SCW_API_TOKEN'.
      * If one wants to use a different `api_url' one can also
        set the `SCW_API_URL' environment variable.

[1mAUTHOR[0m: Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: "Add SSH key"
  community.general.scaleway_sshkey:
    ssh_pub_key: "ssh-rsa AAAA..."
    state: "present"

- name: "Delete SSH key"
  community.general.scaleway_sshkey:
    ssh_pub_key: "ssh-rsa AAAA..."
    state: "absent"

- name: "Add SSH key with explicit token"
  community.general.scaleway_sshkey:
    ssh_pub_key: "ssh-rsa AAAA..."
    state: "present"
    oauth_token: "6ecd2c9b-6f4f-44d4-a187-61a92078d08c"

[1mRETURN VALUES:[0m

   data    This is only present when `state=present'.
        returned: when `state=present'
        sample:
          ssh_public_keys:
          - key: ssh-rsa AAAA....
        type: dict

