> MODULE [1mcommunity.general.gitlab_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gitlab_user.py)

  When the user does not exist in GitLab, it will be created.
  When the user exists and state=absent, the user will be deleted.
  When the user exists and state=blocked, the user will be blocked.
  When changes are made to user, the user will be updated.

[1mOPTIONS[0m (red indicates it is required):

   access_level  The access level to the group.
                 The value `master' is an alias for `maintainer'.
        choices: [guest, reporter, developer, master, maintainer, owner]
        default: guest
        type: str

   api_job_token  GitLab CI job token for logging in.
        default: null
        type: str

   api_oauth_token  GitLab OAuth token for logging in.
        default: null
        type: str

   api_password  The password to use for authentication against the
                 API.
        default: null
        type: str

   api_token  GitLab access token with API permissions.
        default: null
        type: str

   api_url  The resolvable endpoint for the API.
        default: null
        type: str

   api_username  The username to use for authentication against the
                 API.
        default: null
        type: str

   ca_path  The CA certificates bundle to use to verify GitLab server
            certificate.
        default: null
        type: str

   confirm  Require confirmation.
        default: true
        type: bool

   email   The email that belongs to the user.
           Required only if `state=present'.
        default: null
        type: str

   external  Define external parameter for this user.
        default: false
        type: bool

   group   ID or Full path of parent group in the form of group/name.
           Add user as a member to this group.
        default: null
        type: str

   identities  List of identities to be added/updated for this user.
               To remove all other identities from this user, set
               `overwrite_identities=true'.
        default: null
        elements: dict
        type: list
        suboptions:

           extern_uid  User ID for external identity.
          default: null
          type: str

           provider  The name of the external identity provider.
          default: null
          type: str

   isadmin  Grant admin privileges to the user.
        default: false
        type: bool

   name    Name of the user you want to create.
           Required only if `state=present'.
        default: null
        type: str

   overwrite_identities  Overwrite identities with identities added in
                         this module.
                         This means that all identities that the user
                         has and that are not listed in `identities'
                         are removed from the user.
                         This is only done if a list is provided for
                         `identities'. To remove all identities,
                         provide an empty list.
        default: false
        type: bool

   password  The password of the user.
             GitLab server enforces minimum password length to 8, set
             this value with 8 or more characters.
        default: null
        type: str

   reset_password  Whether the user can change its password or not.
        default: false
        type: bool

   sshkey_expires_at  The expiration date of the SSH public key in ISO
                      8601 format `YYYY-MM-DDTHH:MM:SSZ'.
                      This is only used when adding new SSH public
                      keys.
        default: null
        type: str

   sshkey_file  The SSH public key itself.
        default: null
        type: str

   sshkey_name  The name of the SSH public key.
        default: null
        type: str

   state   Create, delete or block a user.
        choices: [present, absent, blocked, unblocked]
        default: present
        type: str

   [1musername[0m  The username of the user.
        type: str

   validate_certs  Whether or not to validate SSL certs when supplying
                   a HTTPS endpoint.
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
      * From community.general 0.2.0 and onwards, name, email
        and password are optional while deleting the user.

[1mREQUIREMENTS:[0m  administrator rights on the GitLab server,
        python-gitlab python module, requests (Python
        library https://pypi.org/project/requests/)


[1mAUTHOR[0m: Werner Dijkerman (@dj-wasabi), Guillaume Martinez (@Lunik), Lennert Mertens (@LennertMertens), Stef Graces (@stgrace)

[1mEXAMPLES:[0m
- name: "Delete GitLab User"
  community.general.gitlab_user:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    username: myusername
    state: absent

- name: "Create GitLab User"
  community.general.gitlab_user:
    api_url: https://gitlab.example.com/
    validate_certs: true
    api_username: dj-wasabi
    api_password: "MySecretPassword"
    name: My Name
    username: myusername
    password: mysecretpassword
    email: me@example.com
    sshkey_name: MySSH
    sshkey_file: ssh-rsa AAAAB3NzaC1yc...
    state: present
    group: super_group/mon_group
    access_level: owner

- name: "Create GitLab User using external identity provider"
  community.general.gitlab_user:
    api_url: https://gitlab.example.com/
    validate_certs: true
    api_token: "{{ access_token }}"
    name: My Name
    username: myusername
    password: mysecretpassword
    email: me@example.com
    identities:
      - provider: Keycloak
        extern_uid: f278f95c-12c7-4d51-996f-758cc2eb11bc
    state: present
    group: super_group/mon_group
    access_level: owner

- name: "Block GitLab User"
  community.general.gitlab_user:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    username: myusername
    state: blocked

- name: "Unblock GitLab User"
  community.general.gitlab_user:
    api_url: https://gitlab.example.com/
    api_token: "{{ access_token }}"
    username: myusername
    state: unblocked

[1mRETURN VALUES:[0m

   error   The error message returned by the GitLab API.
        returned: failed
        sample: '400: path is already in use'
        type: str

   msg     Success or failure message.
        returned: always
        sample: Success
        type: str

   result  JSON-parsed response from the server.
        returned: always
        type: dict

   user    API object.
        returned: always
        type: dict

