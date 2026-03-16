> MODULE [1mansible.builtin.subversion[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/subversion.py)

  Deploy given repository URL / revision to dest. If dest exists,
  update to the specified revision, otherwise perform a checkout.

[1mOPTIONS[0m (red indicates it is required):

   checkout  If `false', do not check out the repository if it does
             not exist locally.
        default: 'yes'
        type: bool

   dest    Absolute path where the repository should be deployed.
           The destination directory must be specified unless
           `checkout=no', `update=no', and `export=no'.
        default: null
        type: path

   executable  Path to svn executable to use. If not supplied, the
               normal mechanism for resolving binary paths will be
               used.
        default: null
        type: path

   export  If `true', do export instead of checkout/update.
        default: 'no'
        type: bool

   force   If `true', modified files will be discarded. If `false',
           module will fail if it encounters modified files. Prior to
           1.9 the default was `true'.
        default: 'no'
        type: bool

   in_place  If the directory exists, then the working copy will be
             checked-out over-the-top using `svn checkout --force'; if
             force is specified then existing files with different
             content are reverted.
        default: 'no'
        type: bool

   password  `--password' parameter passed to svn when svn is less
             than version 1.10.0. This is not secure and the password
             will be leaked to argv.
             `--password-from-stdin' parameter when svn is greater or
             equal to version 1.10.0.
        default: null
        type: str

   [1mrepo[0m    The subversion URL to the repository.
        aliases: [name, repository]
        type: str

   revision  Specific revision to checkout.
        aliases: [rev, version]
        default: HEAD
        type: str

   switch  If `false', do not call svn switch before update.
        default: 'yes'
        type: bool

   update  If `false', do not retrieve new revisions from the origin
           repository.
        default: 'yes'
        type: bool

   username  `--username' parameter passed to svn.
        default: null
        type: str

   validate_certs  If `false', passes the `--trust-server-cert' flag
                   to svn.
                   If `true', does not pass the flag.
        default: 'no'
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * This module does not handle externals.

[1mREQUIREMENTS:[0m  subversion (the command line tool with `svn'
        entrypoint)


[1mAUTHOR[0m: Dane Summers (@dsummersl) <njharman@gmail.com>

[1mEXAMPLES:[0m
- name: Checkout subversion repository to specified folder
  ansible.builtin.subversion:
    repo: svn+ssh://an.example.org/path/to/repo
    dest: /src/checkout

- name: Export subversion directory to folder
  ansible.builtin.subversion:
    repo: svn+ssh://an.example.org/path/to/repo
    dest: /src/export
    export: yes

- name: Get information about the repository whether or not it has already been cloned locally
  ansible.builtin.subversion:
    repo: svn+ssh://an.example.org/path/to/repo
    dest: /src/checkout
    checkout: no
    update: no

