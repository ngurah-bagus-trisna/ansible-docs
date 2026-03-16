> MODULE [1mcommunity.general.facter_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/facter_facts.py)

  Runs the `facter' discovery program
  (https://github.com/puppetlabs/facter) on the remote system,
  returning Ansible facts from the JSON data that can be useful for
  inventory purposes.

[1mOPTIONS[0m (red indicates it is required):

   arguments  Specifies arguments for facter.
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts.
        support: full

[1mREQUIREMENTS:[0m  facter, ruby-json


[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Execute facter no arguments
  community.general.facter_facts:

- name: Execute facter with arguments
  community.general.facter_facts:
    arguments:
      - -p
      - system_uptime
      - timezone
      - is_virtual

[1mRETURN VALUES:[0m

   ansible_facts  Dictionary with one key `facter'.
        returned: always
        type: dict
        contains:

           facter  Dictionary containing facts discovered in the
                   remote system.
          returned: always
          type: dict

