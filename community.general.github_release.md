> MODULE [1mcommunity.general.github_release[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/github_release.py)

  Fetch metadata about GitHub Releases.

[1mOPTIONS[0m (red indicates it is required):

   [1maction[0m  Action to perform.
        choices: [latest_release, create_release]
        type: str

   body    Description of the release when creating a release.
        default: null
        type: str

   draft   Sets if the release is a draft or not. (boolean).
        default: false
        type: bool

   name    Name of release when creating a release.
        default: null
        type: str

   password  The GitHub account password for the user. Mutually
             exclusive with `token'.
        default: null
        type: str

   prerelease  Sets if the release is a prerelease or not. (boolean).
        default: false
        type: bool

   [1mrepo[0m    Repository name.
        type: str

   tag     Tag name when creating a release. Required when using
           `action=create_release'.
        default: null
        type: str

   target  Target of release when creating a release.
        default: null
        type: str

   token   GitHub Personal Access Token for authenticating. Mutually
           exclusive with `password'.
        default: null
        type: str

   [1muser[0m    The GitHub account that owns the repository.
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

[1mREQUIREMENTS:[0m  github3.py >= 1.0.0a3


[1mAUTHOR[0m: Adrian Moisey (@adrianmoisey)

[1mEXAMPLES:[0m
- name: Get latest release of a public repository
  community.general.github_release:
    user: ansible
    repo: ansible
    action: latest_release

- name: Get latest release of testuseer/testrepo
  community.general.github_release:
    token: tokenabc1234567890
    user: testuser
    repo: testrepo
    action: latest_release

- name: Get latest release of test repo using username and password
  community.general.github_release:
    user: testuser
    password: secret123
    repo: testrepo
    action: latest_release

- name: Create a new release
  community.general.github_release:
    token: tokenabc1234567890
    user: testuser
    repo: testrepo
    action: create_release
    tag: test
    target: master
    name: My Release
    body: Some description

[1mRETURN VALUES:[0m

   tag     Version of the created/latest release.
        returned: success
        sample: 1.1.0
        type: str

