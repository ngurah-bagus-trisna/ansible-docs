> MODULE [1mcommunity.general.proxmox_user_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/proxmox_user_info.py)

  Retrieve information about one or more Proxmox VE users.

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

   domain  Restrict results to a specific authentication realm.
        aliases: [realm]
        default: null
        type: str

   user    Restrict results to a specific user.
        aliases: [name]
        default: null
        type: str

   userid  Restrict results to a specific user ID, which is a
           concatenation of a user and domain parts.
        default: null
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4maction_group:[0m
        description: Use `group/community.general.proxmox' in `module_defaults' to set defaults
          for this module.
        membership:
        - community.general.proxmox
        support: full
        version_added: 9.0.0
        version_added_collection: community.general

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mREQUIREMENTS:[0m  proxmoxer, requests


[1mAUTHOR[0m: Tristan Le Guern (@tleguern)

[1mEXAMPLES:[0m
- name: List existing users
  community.general.proxmox_user_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
  register: proxmox_users

- name: List existing users in the pve authentication realm
  community.general.proxmox_user_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
    domain: pve
  register: proxmox_users_pve

- name: Retrieve information about admin@pve
  community.general.proxmox_user_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
    userid: admin@pve
  register: proxmox_user_admin

- name: Alternative way to retrieve information about admin@pve
  community.general.proxmox_user_info:
    api_host: helldorado
    api_user: root@pam
    api_password: "{{ password | default(omit) }}"
    api_token_id: "{{ token_id | default(omit) }}"
    api_token_secret: "{{ token_secret | default(omit) }}"
    user: admin
    domain: pve
  register: proxmox_user_admin

[1mRETURN VALUES:[0m

   proxmox_users  List of users.
        elements: dict
        returned: always, but can be empty
        type: list
        contains:

           comment  Short description of the user.
          returned: on success
          type: str

           domain  User's authentication realm, also the right part of
                   the user ID.
          returned: on success
          type: str

           email  User's email address.
          returned: on success
          type: str

           enabled  User's account state.
          returned: on success
          type: bool

           expire  Expiration date in seconds since EPOCH. Zero means
                   no expiration.
          returned: on success
          type: int

           firstname  User's first name.
          returned: on success
          type: str

           groups  List of groups which the user is a member of.
          elements: str
          returned: on success
          type: list

           keys  User's two factor authentication keys.
          returned: on success
          type: str

           lastname  User's last name.
          returned: on success
          type: str

           tokens  List of API tokens associated to the user.
          elements: dict
          returned: on success
          type: list
          contains:

             comment  Short description of the token.
            returned: on success
            type: str

             expire  Expiration date in seconds since EPOCH. Zero
                     means no expiration.
            returned: on success
            type: int

             privsep  Describe if the API token is further restricted
                      with ACLs or is fully privileged.
            returned: on success
            type: bool

             tokenid  Token name.
            returned: on success
            type: str

           user  User's login name, also the left part of the user ID.
          returned: on success
          type: str

           userid  Proxmox user ID, represented as user@realm.
          returned: on success
          type: str

