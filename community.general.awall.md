> MODULE [1mcommunity.general.awall[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/awall.py)

  This modules allows for enable/disable/activate of `awall' policies.
  Alpine Wall (`awall') generates a firewall configuration from the
  enabled policy files and activates the configuration on the system.

[1mOPTIONS[0m (red indicates it is required):

   activate  Activate the new firewall rules.
             Can be run with other steps or on its own.
             Idempotency is affected if `activate=true', as the module
             will always report a changed state.
        default: false
        type: bool

   name    One or more policy names.
        default: null
        elements: str
        type: list

   state   Whether the policies should be enabled or disabled.
        choices: [disabled, enabled]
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
      * At least one of `name' and `activate' is required.

[1mAUTHOR[0m: Ted Trask (@tdtrask) <ttrask01@yahoo.com>

[1mEXAMPLES:[0m
- name: Enable "foo" and "bar" policy
  community.general.awall:
    name: [foo bar]
    state: enabled

- name: Disable "foo" and "bar" policy and activate new rules
  community.general.awall:
    name:
      - foo
      - bar
    state: disabled
    activate: false

- name: Activate currently enabled firewall rules
  community.general.awall:
    activate: true

