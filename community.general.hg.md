> MODULE [1mcommunity.general.hg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hg.py)

  Manages Mercurial (hg) repositories. Supports SSH, HTTP/S and local
  address.

[1mOPTIONS[0m (red indicates it is required):

   clone   If `false', do not clone the repository if it does not
           exist locally.
        default: true
        type: bool

   dest    Absolute path of where the repository should be cloned to.
           This parameter is required, unless clone and update are set
           to no.
        default: null
        type: path

   executable  Path to hg executable to use. If not supplied, the
               normal mechanism for resolving binary paths will be
               used.
        default: null
        type: str

   force   Discards uncommitted changes. Runs `hg update -C'.
        default: false
        type: bool

   purge   Deletes untracked files. Runs `hg purge'.
        default: false
        type: bool

   [1mrepo[0m    The repository address.
        aliases: [name]
        type: str

   revision  Equivalent `-r' option in hg command which could be the
             changeset, revision number, branch name or even tag.
        aliases: [version]
        default: null
        type: str

   update  If `false', do not retrieve new revisions from the origin
           repository.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * This module does not support push capability. See
        https://github.com/ansible/ansible/issues/31156.
      * If the task seems to be hanging, first verify remote
        host is in `known_hosts'. SSH will prompt user to
        authorize the first contact with a remote host. To avoid
        this prompt, one solution is to add the remote host
        public key in `/etc/ssh/ssh_known_hosts' before calling
        the hg module, with the following command: `ssh-keyscan
        remote_host.com >> /etc/ssh/ssh_known_hosts'.
      * As per 01 Dec 2018, Bitbucket has dropped support for
        TLSv1 and TLSv1.1 connections. As such, if the
        underlying system still uses a Python version below
        2.7.9, you will have issues checking out bitbucket
        repositories. See
        https://bitbucket.org/blog/deprecating-tlsv1-tlsv1-1-2018-12-01.

[1mAUTHOR[0m: Yeukhon Wong (@yeukhon)

[1mEXAMPLES:[0m
- name: Ensure the current working copy is inside the stable branch and deletes untracked files if any.
  community.general.hg:
    repo: https://bitbucket.org/user/repo1
    dest: /home/user/repo1
    revision: stable
    purge: true

- name: Get information about the repository whether or not it has already been cloned locally.
  community.general.hg:
    repo: git://bitbucket.org/user/repo
    dest: /srv/checkout
    clone: false
    update: false

