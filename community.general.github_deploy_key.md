> MODULE [1mcommunity.general.github_deploy_key[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/github_deploy_key.py)

  Adds or removes deploy keys for GitHub repositories. Supports
  authentication using username and password, username and password
  and 2-factor authentication code (OTP), OAuth2 token, or personal
  access token. Admin rights on the repository are required.

[1mOPTIONS[0m (red indicates it is required):

   force   If `true', forcefully adds the deploy key by deleting any
           existing deploy key with the same public key or title.
        default: false
        type: bool

   github_url  The base URL of the GitHub API.
        default: https://api.github.com
        type: str

   [1mkey[0m     The SSH public key to add to the repository as a deploy
           key.
        type: str

   [1mname[0m    The name for the deploy key.
        aliases: [title, label]
        type: str

   otp     The 6 digit One Time Password for 2-Factor Authentication.
           Required together with `username' and `password'.
        default: null
        type: int

   [1mowner[0m   The name of the individual account or organization that
           owns the GitHub repository.
        aliases: [account, organization]
        type: str

   password  The password to authenticate with. Alternatively, a
             personal access token can be used instead of `username'
             and `password' combination.
        default: null
        type: str

   read_only  If `true', the deploy key will only be able to read
              repository contents. Otherwise, the deploy key will be
              able to read and write.
        default: true
        type: bool

   [1mrepo[0m    The name of the GitHub repository.
        aliases: [repository]
        type: str

   state   The state of the deploy key.
        choices: [present, absent]
        default: present
        type: str

   token   The OAuth2 token or personal access token to authenticate
           with. Mutually exclusive with `password'.
        default: null
        type: str

   username  The username to authenticate with. Should not be set when
             using personal access token.
        default: null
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
      * Refer to GitHub's API documentation here:
        https://developer.github.com/v3/repos/keys/.

[1mAUTHOR[0m: Ali (@bincyber)

[1mEXAMPLES:[0m
- name: Add a new read-only deploy key to a GitHub repository using basic authentication
  community.general.github_deploy_key:
    owner: "johndoe"
    repo: "example"
    name: "new-deploy-key"
    key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDAwXxn7kIMNWzcDfou..."
    read_only: true
    username: "johndoe"
    password: "supersecretpassword"

- name: Remove an existing deploy key from a GitHub repository
  community.general.github_deploy_key:
    owner: "johndoe"
    repository: "example"
    name: "new-deploy-key"
    key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDAwXxn7kIMNWzcDfou..."
    force: true
    username: "johndoe"
    password: "supersecretpassword"
    state: absent

- name: Add a new deploy key to a GitHub repository, replace an existing key, use an OAuth2 token to authenticate
  community.general.github_deploy_key:
    owner: "johndoe"
    repository: "example"
    name: "new-deploy-key"
    key: "{{ lookup('file', '~/.ssh/github.pub') }}"
    force: true
    token: "ABAQDAwXxn7kIMNWzcDfo..."

- name: Re-add a deploy key to a GitHub repository but with a different name
  community.general.github_deploy_key:
    owner: "johndoe"
    repository: "example"
    name: "replace-deploy-key"
    key: "{{ lookup('file', '~/.ssh/github.pub') }}"
    username: "johndoe"
    password: "supersecretpassword"

- name: Add a new deploy key to a GitHub repository using 2FA
  community.general.github_deploy_key:
    owner: "johndoe"
    repo: "example"
    name: "new-deploy-key-2"
    key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDAwXxn7kIMNWzcDfou..."
    username: "johndoe"
    password: "supersecretpassword"
    otp: 123456

- name: Add a read-only deploy key to a repository hosted on GitHub Enterprise
  community.general.github_deploy_key:
    github_url: "https://api.example.com"
    owner: "janedoe"
    repo: "example"
    name: "new-deploy-key"
    key: "ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDAwXxn7kIMNWzcDfou..."
    read_only: true
    username: "janedoe"
    password: "supersecretpassword"

[1mRETURN VALUES:[0m

   error   The error message returned by the GitHub API.
        returned: failed
        sample: key is already in use
        type: str

   http_status_code  The HTTP status code returned by the GitHub API.
        returned: failed
        sample: 400
        type: int

   id      The key identifier assigned by GitHub for the deploy key.
        returned: changed
        sample: 24381901
        type: int

   msg     The status message describing what occurred.
        returned: always
        sample: Deploy key added successfully
        type: str

