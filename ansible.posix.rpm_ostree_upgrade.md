> MODULE [1mansible.posix.rpm_ostree_upgrade[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/rpm_ostree_upgrade.py)

  Manage an rpm-ostree upgrade transactions.

[1mOPTIONS[0m (red indicates it is required):

   allow_downgrade  Allow for the upgrade to be a chronologically
                    older tree.
        default: false
        type: bool

   cache_only  Perform the transaction using only pre-cached data, do
               not download.
        default: false
        type: bool

   os      The OSNAME upon which to operate.
        default: ''
        type: str

   peer    Force peer-to-peer connection instead of using a system
           message bus.
        default: false
        type: bool

[1mREQUIREMENTS:[0m  rpm-ostree


[1mAUTHOR[0m: Adam Miller (@maxamillion)

[1mMETADATA[0m:           metadata_version: '1.1'
          status:
          - preview
          supported_by: community

[1mEXAMPLES:[0m
- name: Upgrade the rpm-ostree image without options, accept all defaults
  ansible.posix.rpm_ostree_upgrade:

- name: Upgrade the rpm-ostree image allowing downgrades
  ansible.posix.rpm_ostree_upgrade:
    allow_downgrade: true

[1mRETURN VALUES:[0m

   msg     The command standard output
        returned: always
        sample: No upgrade available.
        type: str

