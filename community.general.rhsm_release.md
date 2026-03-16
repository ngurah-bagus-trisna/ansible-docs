> MODULE [1mcommunity.general.rhsm_release[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rhsm_release.py)

  Sets or unsets the release version used by RHSM repositories.

[1mOPTIONS[0m (red indicates it is required):

   release  RHSM release version to use.
            To unset either pass `null' for this option, or omit this
            option.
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
      * This module will fail on an unregistered system. Use the
        community.general.redhat_subscription module to register
        a system prior to setting the RHSM release.
      * It is possible to interact with `subscription-manager'
        only as root, so root permissions are required to
        successfully run this module.

[1mREQUIREMENTS:[0m  Red Hat Enterprise Linux 6+ with
        subscription-manager installed


[1mAUTHOR[0m: Sean Myers (@seandst)

[1mEXAMPLES:[0m
# Set release version to 7.1
- name: Set RHSM release version
  community.general.rhsm_release:
    release: "7.1"

# Set release version to 6Server
- name: Set RHSM release version
  community.general.rhsm_release:
    release: "6Server"

# Unset release version
- name: Unset RHSM release release
  community.general.rhsm_release:
    release:

[1mRETURN VALUES:[0m

   current_release  The current RHSM release version value.
        returned: success
        type: str

