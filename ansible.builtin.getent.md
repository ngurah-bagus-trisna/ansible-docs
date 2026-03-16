> MODULE [1mansible.builtin.getent[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/getent.py)

  Runs getent against one of its various databases and returns
  information into the host's facts, in a `getent_<database>' prefixed
  variable.

[1mOPTIONS[0m (red indicates it is required):

   [1mdatabase[0m  The name of a getent database supported by the target
             system (passwd, group, hosts, etc).
        type: str

   fail_key  If a supplied key is missing this will make the task fail
             if `true'.
        default: 'yes'
        type: bool

   key     Key from which to return values from the specified
           database, otherwise the full contents are returned.
        default: null
        type: str

   service  Override all databases with the specified service
            The underlying system must support the service flag which
            is not always available.
        default: null
        type: str

   split   Character used to split the database values into
           lists/arrays such as `:' or `\t', otherwise it will try to
           pick one depending on the database.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * Not all databases support enumeration, check system
        documentation for details.

[1mAUTHOR[0m: Brian Coca (@bcoca)

[1mEXAMPLES:[0m
- name: Get root user info
  ansible.builtin.getent:
    database: passwd
    key: root
- ansible.builtin.debug:
    var: ansible_facts.getent_passwd

- name: Get all groups
  ansible.builtin.getent:
    database: group
    split: ':'
- ansible.builtin.debug:
    var: ansible_facts.getent_group

- name: Get all hosts, split by tab
  ansible.builtin.getent:
    database: hosts
- ansible.builtin.debug:
    var: ansible_facts.getent_hosts

- name: Get http service info, no error if missing
  ansible.builtin.getent:
    database: services
    key: http
    fail_key: False
- ansible.builtin.debug:
    var: ansible_facts.getent_services

- name: Get user password hash (requires sudo/root)
  ansible.builtin.getent:
    database: shadow
    key: www-data
    split: ':'
- ansible.builtin.debug:
    var: ansible_facts.getent_shadow

[1mRETURN VALUES:[0m

   ansible_facts  Facts to add to ansible_facts.
        returned: always
        type: dict
        contains:

           getent_<database>  A list of results or a single result as
                              a list of the fields the db provides
                              The list elements depend on the database
                              queried, see getent man page for the
                              structure
                              Starting at 2.11 it now returns multiple
                              duplicate entries, previously it only
                              returned the last one
          returned: always
          type: list

