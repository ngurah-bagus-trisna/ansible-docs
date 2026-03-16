> MODULE [1mcommunity.general.proxmox_pool[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_pool.py)

  Create or delete a pool for Proxmox VE clusters.
  For pool members management please consult
  community.general.proxmox_pool_member module.

[1mOPTIONS[0m (red indicates it is required):

   [1mapi_host[0m  Specify the target host of the Proxmox VE cluster.
        type: str

   api_password  Specify the password to authenticate with.
                 You can use `PROXMOX_PASSWORD' environment variable.
        default: null
        type: str

   api_port  Specify the target port of the Proxmox VE cluster.
             Uses the `PROXMOX_PORT' environment variable if not
             specified.
        default: null
        type: int

   api_token_id  Specify the token ID.
                 Requires `proxmoxer>=1.1.0' to work.
        default: null
        type: str

   api_token_secret  Specify the token secret.
                     Requires `proxmoxer>=1.1.0' to work.
        default: null
        type: str

   [1mapi_user[0m  Specify the user to authenticate with.
        type: str

   comment  Specify the description for the pool.
            Parameter is ignored when pool already exists or
            `state=absent'.
        default: null
        type: str

   [1mpoolid[0m  The pool ID.
        aliases: [name]
        type: str

   state   Indicate desired state of the pool.
           The pool must be empty prior deleting it with
           `state=absent'.
        choices: [present, absent]
        default: present
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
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

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full
        version_added: 9.0.0
        version_added_collection: community.general

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Sergei Antipov (@UnderGreen) <greendayonfire@gmail.com>

[1mEXAMPLES:[0m
- name: Create new Proxmox VE pool
  community.general.proxmox_pool:
    api_host: node1
    api_user: root@pam
    api_password: password
    poolid: test
    comment: 'New pool'

- name: Delete the Proxmox VE pool
  community.general.proxmox_pool:
    api_host: node1
    api_user: root@pam
    api_password: password
    poolid: test
    state: absent

[1mRETURN VALUES:[0m

   msg     A short message on what the module did.
        returned: always
        sample: Pool test successfully created
        type: str

   poolid  The pool ID.
        returned: success
        sample: test
        type: str

