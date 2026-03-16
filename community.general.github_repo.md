> MODULE [1mcommunity.general.github_repo[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/github_repo.py)

  Manages Github repositories using PyGithub library.
  Authentication can be done with `access_token' or with `username'
  and `password'.

[1mOPTIONS[0m (red indicates it is required):

   access_token  Token parameter for authentication.
                 This is only needed when not using `username' and
                 `password'.
        default: null
        type: str

   api_url  URL to the GitHub API if not using github.com but you own
            instance.
        default: https://api.github.com
        type: str

   description  Description for the repository.
                Defaults to empty if `force_defaults=true', which is
                the default in this module.
                Defaults to empty if `force_defaults=false' when
                creating a new repository.
                This is only used when `state' is `present'.
        default: null
        type: str

   force_defaults  Overwrite current `description' and `private'
                   attributes with defaults if set to `true', which
                   currently is the default.
                   The default for this option will be deprecated in a
                   future version of this collection, and eventually
                   change to `false'.
        default: true
        type: bool

   [1mname[0m    Repository name.
        type: str

   organization  Organization for the repository.
                 When `state=present', the repository will be created
                 in the current user profile.
        default: null
        type: str

   password  Password used for authentication.
             This is only needed when not using `access_token'.
        default: null
        type: str

   private  Whether the repository should be private or not.
            Defaults to `false' if `force_defaults=true', which is the
            default in this module.
            Defaults to `false' if `force_defaults=false' when
            creating a new repository.
            This is only used when `state=present'.
        default: null
        type: bool

   state   Whether the repository should exist or not.
        choices: [absent, present]
        default: present
        type: str

   username  Username used for authentication.
             This is only needed when not using `access_token'.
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
      * For Python 3, PyGithub>=1.54 should be used.
      * For Python 3.5, PyGithub==1.54 should be used. More
        information:
        https://pygithub.readthedocs.io/en/latest/changes.html#version-1-54-november-30-2020.
      * For Python 2.7, PyGithub==1.45 should be used. More
        information:
        https://pygithub.readthedocs.io/en/latest/changes.html#version-1-45-december-29-2019.

[1mREQUIREMENTS:[0m  PyGithub>=1.54


[1mAUTHOR[0m: Álvaro Torres Cogollo (@atorrescogollo)

[1mEXAMPLES:[0m
- name: Create a Github repository
  community.general.github_repo:
    access_token: mytoken
    organization: MyOrganization
    name: myrepo
    description: "Just for fun"
    private: true
    state: present
    force_defaults: false
  register: result

- name: Delete the repository
  community.general.github_repo:
    username: octocat
    password: password
    organization: MyOrganization
    name: myrepo
    state: absent
  register: result

[1mRETURN VALUES:[0m

   repo    Repository information as JSON. See
           https://docs.github.com/en/rest/reference/repos#get-a-repository.
        returned: success and `state=present'
        type: dict

