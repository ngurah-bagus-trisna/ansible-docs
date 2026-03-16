> MODULE [1mcommunity.general.rhsm_repository[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rhsm_repository.py)

  Manage (Enable/Disable) RHSM repositories to the Red Hat
  Subscription Management entitlement platform using the
  `subscription-manager' command.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    The ID of repositories to enable.
           To operate on several repositories this can accept a comma
           separated list or a YAML list.
        elements: str
        type: list

   purge   Disable all currently enabled repositories that are not not
           specified in `name'. Only set this to `true' if passing in
           a list of repositories to the `name' field. Using this with
           `loop' will most likely not have the desired result.
        default: false
        type: bool

   state   If state is equal to present or disabled, indicates the
           desired repository state.
           In community.general 10.0.0 the states `present' and
           `absent' have been removed. Please use `enabled' and
           `disabled' instead.
        choices: [enabled, disabled]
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
        support: full

[1mNOTES:[0m
      * In order to manage RHSM repositories the system must be
        already registered to RHSM manually or using the Ansible
        community.general.redhat_subscription module.
      * It is possible to interact with `subscription-manager'
        only as root, so root permissions are required to
        successfully run this module.

[1mREQUIREMENTS:[0m  subscription-manager


[1mAUTHOR[0m: Giovanni Sciortino (@giovannisciortino)

[1mEXAMPLES:[0m
- name: Enable a RHSM repository
  community.general.rhsm_repository:
    name: rhel-7-server-rpms

- name: Disable all RHSM repositories
  community.general.rhsm_repository:
    name: '*'
    state: disabled

- name: Enable all repositories starting with rhel-6-server
  community.general.rhsm_repository:
    name: rhel-6-server*
    state: enabled

- name: Disable all repositories except rhel-7-server-rpms
  community.general.rhsm_repository:
    name: rhel-7-server-rpms
    purge: true

[1mRETURN VALUES:[0m

   repositories  The list of RHSM repositories with their states.
                 When this module is used to change the repository
                 states, this list contains the updated states after
                 the changes.
        returned: success
        type: list

