> MODULE [1mcommunity.general.copr[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/copr.py)

  This module can enable, disable or remove the specified repository.

[1mOPTIONS[0m (red indicates it is required):

   chroot  The name of the chroot that you want to
           enable/disable/remove in the project, for example
           `epel-7-x86_64'. Default chroot is determined by the
           operating system, version of the operating system, and
           architecture on which the module is run.
        default: null
        type: str

   excludepkgs  List of packages to exclude.
        default: null
        elements: str
        type: list

   host    The Copr host to work with.
        default: copr.fedorainfracloud.org
        type: str

   includepkgs  List of packages to include.
        default: null
        elements: str
        type: list

   [1mname[0m    Copr directory name, for example `@copr/copr-dev'.
        type: str

   protocol  This indicate which protocol to use with the host.
        default: https
        type: str

   state   Whether to set this project as `enabled', `disabled', or
           `absent'.
        choices: [absent, enabled, disabled]
        default: enabled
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
      * Supports `check_mode'.

[1mREQUIREMENTS:[0m  dnf, dnf-plugins-core


[1mAUTHOR[0m: Silvie Chlupova (@schlupov) <schlupov@redhat.com>

[1mEXAMPLES:[0m
- name: Enable project Test of the user schlupov
  community.general.copr:
    host: copr.fedorainfracloud.org
    state: enabled
    name: schlupov/Test
    chroot: fedora-31-x86_64

- name: Remove project integration_tests of the group copr
  community.general.copr:
    state: absent
    name: '@copr/integration_tests'

[1mRETURN VALUES:[0m

   repo    Path to the project on the host.
        returned: success
        sample: copr.fedorainfracloud.org/group_copr/integration_tests
        type: str

   repo_filename  The name of the repo file in which the copr project
                  information is stored.
        returned: success
        sample: _copr:copr.fedorainfracloud.org:group_copr:integration_tests.repo
        type: str

