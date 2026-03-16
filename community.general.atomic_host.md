> MODULE [1mcommunity.general.atomic_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/atomic_host.py)

  Manage the atomic host platform.
  Rebooting of Atomic host platform should be done outside this
  module.
[1mDEPRECATED: [0m
	Reason: Project Atomic was sunset by the end of 2019.
	Will be removed in: community.general 13.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   revision  The version number of the atomic host to be deployed.
             Providing `latest' will upgrade to the latest available
             version.
        aliases: [version]
        default: latest
        type: str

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
      * Host should be an atomic platform (verified by existence
        of '/run/ostree-booted' file).
      * According to https://projectatomic.io/ the project has
        been sunset around 2019/2020, in favor of `podman' and
        Fedora CoreOS.

[1mREQUIREMENTS:[0m  atomic


[1mAUTHOR[0m: Saravanan KR (@krsacme)

[1mEXAMPLES:[0m
- name: Upgrade the atomic host platform to the latest version (atomic host upgrade)
  community.general.atomic_host:
    revision: latest

- name: Deploy a specific revision as the atomic host (atomic host deploy 23.130)
  community.general.atomic_host:
    revision: 23.130

[1mRETURN VALUES:[0m

   msg     The command standard output.
        returned: always
        sample: Already on latest
        type: str

