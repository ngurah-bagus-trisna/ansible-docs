> MODULE [1mansible.builtin.git[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/git.py)

  Manage [4mgit[0m checkouts of repositories to deploy files or
  software.

[1mOPTIONS[0m (red indicates it is required):

   accept_hostkey  Will ensure or not that `-o
                   StrictHostKeyChecking=no' is present as an ssh
                   option.
                   Be aware that this disables a protection against
                   MITM attacks.
                   Those using OpenSSH >= 7.5 might want to use
                   `accept_newhostkey' or set `ssh_opts' to
                   `StrictHostKeyChecking=accept-new' instead, it does
                   not remove the MITM issue but it does restrict it
                   to the first attempt.
        default: 'no'
        type: bool

   accept_newhostkey  As of OpenSSH 7.5, `-o
                      StrictHostKeyChecking=accept-new' can be used
                      which is safer and will only accepts host keys
                      which are not present or are the same. If
                      `true', ensure that `-o
                      StrictHostKeyChecking=accept-new' is present as
                      an ssh option.
        default: 'no'
        type: bool

   archive  Specify archive file path with extension. If specified,
            creates an archive file of the specified format containing
            the tree structure for the source tree. Allowed archive
            formats ["zip", "tar.gz", "tar", "tgz"].
            This will clone and perform git archive from local
            directory as not all git servers support git archive.
        default: null
        type: path

   archive_prefix  Specify a prefix to add to each file path in
                   archive. Requires `archive' to be specified.
        default: null
        type: str

   bare    If `true', repository will be created as a bare repo,
           otherwise it will be a standard repo with a workspace.
        default: 'no'
        type: bool

   clone   If `false', do not clone the repository even if it does not
           exist locally.
        default: 'yes'
        type: bool

   depth   Create a shallow clone with a history truncated to the
           specified number or revisions. The minimum possible value
           is `1', otherwise ignored. Needs [4mgit>=1.9.1[0m to work
           correctly.
        default: null
        type: int

   [1mdest[0m    The path of where the repository should be checked out.
           This is equivalent to `git clone [repo_url] [directory]'.
           The repository named in `repo' is not appended to this path
           and the destination directory must be empty. This parameter
           is required, unless `clone' is set to `false'.
        type: path

   executable  Path to git executable to use. If not supplied, the
               normal mechanism for resolving binary paths will be
               used.
        default: null
        type: path

   force   If `true', any modified files in the working repository
           will be discarded.  Prior to 0.7, this was always `true'
           and could not be disabled.  Prior to 1.9, the default was
           `true'.
        default: 'no'
        type: bool

   gpg_allowlist  A list of trusted GPG fingerprints to compare to the
                  fingerprint of the GPG-signed commit.
                  Only used when `verify_commit=yes'.
                  Use of this feature requires Git 2.6+ due to its
                  reliance on git's `--raw' flag to `verify-commit'
                  and `verify-tag'.
                  Alias `gpg_allowlist' is added in version 2.17.
                  Alias `gpg_whitelist' is deprecated and will be
                  removed in version 2.21.
        aliases: [gpg_whitelist]
        default: []
        elements: str
        type: list

   key_file  Specify an optional private key file path, on the target
             host, to use for the checkout.
             This ensures `IdentitiesOnly=yes' is present in
             `ssh_opts'.
        default: null
        type: path

   recursive  If `false', repository will be cloned without the
              `--recursive' option, skipping sub-modules.
        default: 'yes'
        type: bool

   reference  Reference repository (see `git clone --reference ...').
        default: null
        type: str

   refspec  Add an additional refspec to be fetched. If version is set
            to a [4mSHA-1[0m not reachable from any branch or tag,
            this option may be necessary to specify the ref containing
            the [4mSHA-1[0m. Uses the same syntax as the `git fetch'
            command. An example value could be "refs/meta/config".
        default: null
        type: str

   remote  Name of the remote.
        default: origin
        type: str

   [1mrepo[0m    git, SSH, or HTTP(S) protocol address of the git
           repository.
           Avoid embedding usernames and passwords within Git
           repository URLs. This practice is insecure and can lead to
           unauthorized access to your repositories. For secure
           authentication, configure SSH keys (recommended) or use a
           credential helper. See Git documentation on SSH
           keys/credential helpers for instructions.
        aliases: [name]
        type: str

   separate_git_dir  The path to place the cloned repository. If
                     specified, Git repository can be separated from
                     working tree.
        default: null
        type: path

   single_branch  Clone only the history leading to the tip of the
                  specified revision.
        default: 'no'
        type: bool

   ssh_opts  Options git will pass to ssh when used as protocol, it
             works via `git''s `GIT_SSH'/`GIT_SSH_COMMAND' environment
             variables.
             For older versions it appends `GIT_SSH_OPTS' (specific to
             this module) to the variables above or via a wrapper
             script.
             Other options can add to this list, like `key_file' and
             `accept_hostkey'.
             An example value could be `-o StrictHostKeyChecking=no'
             (although this particular option is better set by
             `accept_hostkey').
             The module ensures that `BatchMode=yes' is always present
             to avoid prompts.
        default: null
        type: str

   track_submodules  If `true', submodules will track the latest
                     commit on their master branch (or other branch
                     specified in `.gitmodules').  If `false',
                     submodules will be kept at the revision specified
                     by the main project. This is equivalent to
                     specifying the `--remote' flag to git submodule
                     update.
        default: 'no'
        type: bool

   umask   The umask to set before doing any checkouts, or any other
           repository maintenance.
        default: null
        type: raw

   update  If `false', do not retrieve new revisions from the origin
           repository.
           Operations like archive will work on the existing (old)
           repository and might not respond to changes to the options
           version or remote.
        default: 'yes'
        type: bool

   verify_commit  If `true', when cloning or checking out a `version'
                  verify the signature of a GPG signed commit. This
                  requires git version>=2.1.0 to be installed. The
                  commit MUST be signed and the public key MUST be
                  present in the GPG keyring.
        default: 'no'
        type: bool

   version  What version of the repository to check out. This can be
            the literal string `HEAD', a branch name, a tag name. It
            can also be a [4mSHA-1[0m hash, in which case `refspec'
            needs to be specified if the given revision is not already
            available.
        default: HEAD
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * If the task seems to be hanging, first verify remote
        host is in `known_hosts'. SSH will prompt user to
        authorize the first contact with a remote host.  To
        avoid this prompt, one solution is to use the option
        accept_hostkey. Another solution is to add the remote
        host public key in `/etc/ssh/ssh_known_hosts' before
        calling the git module, with the following command:
        `ssh-keyscan -H remote_host.com >>
        /etc/ssh/ssh_known_hosts'.

[1mREQUIREMENTS:[0m  git>=1.7.1 (the command line tool)


[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Git checkout
  ansible.builtin.git:
    repo: 'https://github.com/ansible/ansible.git'
    dest: /tmp/checkout
    version: release-0.22

- name: Read-write git checkout from github
  ansible.builtin.git:
    repo: git@github.com:ansible/ansible.git
    dest: /tmp/checkout

- name: Just ensuring the repo checkout exists
  ansible.builtin.git:
    repo: 'https://github.com/ansible/ansible.git'
    dest: /tmp/checkout
    update: no

- name: Just get information about the repository whether or not it has already been cloned locally
  ansible.builtin.git:
    repo: git@github.com:ansible/ansible.git
    dest: /tmp/checkout
    clone: no
    update: no

- name: Checkout a github repo and use refspec to fetch all pull requests
  ansible.builtin.git:
    repo: 'https://github.com/ansible/ansible.git'
    dest: /tmp/checkout
    refspec: '+refs/pull/*:refs/heads/*'

- name: Create git archive from repo
  ansible.builtin.git:
    repo: git@github.com:ansible/ansible.git
    dest: /tmp/checkout
    archive: /tmp/ansible.zip

- name: Clone a repo with separate git directory
  ansible.builtin.git:
    repo: 'https://github.com/ansible/ansible.git'
    dest: /tmp/checkout
    separate_git_dir: /tmp/repo

- name: Example clone of a single branch
  ansible.builtin.git:
    repo: git@github.com:ansible/ansible.git
    dest: /tmp/checkout
    single_branch: yes
    version: master

- name: Avoid hanging when http(s) password is missing
  ansible.builtin.git:
    repo: 'https://github.com/ansible/ansible.git'
    dest: /tmp/checkout
  environment:
    GIT_TERMINAL_PROMPT: 0 # reports "terminal prompts disabled" on missing password
    # or GIT_ASKPASS: /bin/true # for git before version 2.3.0, reports "Authentication failed" on missing password

[1mRETURN VALUES:[0m

   after   Last commit revision of the repository retrieved during the
           update.
        returned: success
        sample: 4c020102a9cd6fe908c9a4a326a38f972f63a903
        type: str

   before  Commit revision before the repository was updated, "null"
           for new repository.
        returned: success
        sample: 67c04ebe40a003bda0efb34eacfb93b0cafdf628
        type: str

   git_dir_before  Contains the original path of .git directory if it
                   is changed.
        returned: success
        sample: /path/to/old/git/dir
        type: str

   git_dir_now  Contains the new path of .git directory if it is
                changed.
        returned: success
        sample: /path/to/new/git/dir
        type: str

   remote_url_changed  Contains True or False whether or not the
                       remote URL was changed.
        returned: success
        sample: true
        type: bool

