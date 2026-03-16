> MODULE [1mcommunity.general.sysupgrade[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sysupgrade.py)

  Manage OpenBSD system upgrades using `sysupgrade'.

[1mOPTIONS[0m (red indicates it is required):

   fetch_only  Fetch and verify files and create `/bsd.upgrade' but do
               not reboot.
               Set to `false' if you want `sysupgrade' to reboot. This
               will cause Ansible to error, as it expects the module
               to exit gracefully. See the examples.
        default: true
        type: bool

   force   Force upgrade (for snapshots only).
        default: false
        type: bool

   installurl  OpenBSD mirror top-level URL for fetching an upgrade.
               By default, the mirror URL is pulled from
               `/etc/installurl'.
        default: null
        type: str

   keep_files  Keep the files under `/home/_sysupgrade'.
               By default, the files will be deleted after the
               upgrade.
        default: false
        type: bool

   snapshot  Apply the latest snapshot.
             Otherwise release will be applied.
        default: false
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

[1mAUTHOR[0m: Andrew Klaus (@precurse)

[1mEXAMPLES:[0m
- name: Upgrade to latest release
  community.general.sysupgrade:
  register: sysupgrade

- name: Upgrade to latest snapshot
  community.general.sysupgrade:
    snapshot: true
    installurl: https://cloudflare.cdn.openbsd.org/pub/OpenBSD
  register: sysupgrade

- name: Reboot to apply upgrade if needed
  ansible.builtin.reboot:
  when: sysupgrade.changed

# Note: Ansible will error when running this way due to how
#   the reboot is forcefully handled by sysupgrade:

- name: Have sysupgrade automatically reboot
  community.general.sysupgrade:
    fetch_only: false
  ignore_errors: true

[1mRETURN VALUES:[0m

   rc      The command return code (0 means success).
        returned: always
        type: int

   stderr  Sysupgrade standard error.
        returned: always
        sample: 'sysupgrade: need root privileges'
        type: str

   stdout  Sysupgrade standard output.
        returned: always
        type: str

