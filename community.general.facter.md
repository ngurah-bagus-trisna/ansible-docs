> MODULE [1mcommunity.general.facter[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/facter.py)

  Runs the `facter' discovery program
  (https://github.com/puppetlabs/facter) on the remote system,
  returning JSON data that can be useful for inventory purposes.
[1mDEPRECATED: [0m
	Reason: The module has been replaced by M(community.general.facter_facts).
	Will be removed in: community.general 12.0.0
	Alternatives: Use M(community.general.facter_facts) instead.

[1mOPTIONS[0m (red indicates it is required):

   arguments  Specifies arguments for facter.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  facter, ruby-json


[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
# Example command-line invocation
# ansible www.example.net -m facter

- name: Execute facter no arguments
  community.general.facter:

- name: Execute facter with arguments
  community.general.facter:
    arguments:
      - -p
      - system_uptime
      - timezone
      - is_virtual

