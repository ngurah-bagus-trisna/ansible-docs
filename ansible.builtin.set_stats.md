> MODULE [1mansible.builtin.set_stats[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/set_stats.py)

  This module allows setting/accumulating stats on the current ansible
  run, either per host or for all hosts in the run.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   aggregate  Whether the provided value is aggregated to the existing
              stat `true' or will replace it `false'.
        default: true
        type: bool

   [1mdata[0m    A dictionary of which each key represents a stat (or
           variable) you want to keep track of.
        type: dict

   per_host  Whether the stats are per host or for all hosts in the
             run.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        details: While the action plugin does do some of the work it relies on the core engine
          to actually create the variables, that part cannot be overridden
        support: partial

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: none

        [4mbypass_task_loop:[0m
        description: These tasks ignore the `loop' and `with_' keywords
        support: none

        [4mcore:[0m
        description: This is a 'core engine' feature and is not implemented like most task
          actions, so it is not overridable in any way via the plugin system.
        details: While parts of this action are implemented in core, other parts are still
          available as normal plugins and can be partially overridden
        support: partial

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: all
        support: N/A

        [4mbecome:[0m
        description: Is usable alongside become keywords
        support: none

        [4mconnection:[0m
        description: Uses the target's configured connection information to execute code on
          it
        support: none

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

        [4mignore_conditional:[0m
        description: The action is not subject to conditional execution so it will ignore
          the `when:' keyword
        support: none

        [4muntil:[0m
        description: Denotes if this action obeys until/retry/poll keywords
        support: none

        [4mtags:[0m
        description: Allows for the 'tags' keyword to control the selection of this action
          for execution
        support: full

[1mNOTES:[0m
      * In order for custom stats to be displayed, you must set
        `show_custom_stats' in section `[defaults]' in
        `ansible.cfg' or by defining environment variable
        `ANSIBLE_SHOW_CUSTOM_STATS' to `true'. See the
        [ansible.builtin.default] callback plugin for details.

[1mAUTHOR[0m: Brian Coca (@bcoca)

[1mEXAMPLES:[0m
- name: Aggregating packages_installed stat per host
  ansible.builtin.set_stats:
    data:
      packages_installed: 31
    per_host: yes

- name: Aggregating random stats for all hosts using complex arguments
  ansible.builtin.set_stats:
    data:
      one_stat: 11
      other_stat: "{{ local_var * 2 }}"
      another_stat: "{{ some_registered_var.results | map(attribute='ansible_facts.some_fact') | list }}"
    per_host: no

- name: Setting stats (not aggregating)
  ansible.builtin.set_stats:
    data:
      the_answer: 42
    aggregate: no

