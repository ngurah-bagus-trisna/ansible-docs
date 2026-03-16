> MODULE [1mansible.builtin.gather_facts[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/gather_facts.py)

  This module takes care of executing the configured facts modules,
  the default is to use the ansible.builtin.setup module.
  This module is automatically called by playbooks to gather useful
  variables about remote hosts that can be used in playbooks.
  It can also be executed directly by `/usr/bin/ansible' to check what
  variables are available to a host.
  Ansible provides many [4mfacts[0m about the system, automatically.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   parallel  A toggle that controls if the fact modules are executed
             in parallel or serially and in order. This can guarantee
             the merge order of module facts at the expense of
             performance.
             By default it will be true if more than one fact module
             is used.
             For low cost/delay fact modules parallelism overhead
             might end up meaning the whole process takes longer. Test
             your specific case to see if it is a speed improvement or
             not.
             The `ansible_facts_parallel' variable can be used to set
             this option, overriding the default, but not the direct
             assignment of the option in the task.
        default: null
        type: bool

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        details: while this action does not support the task 'async' keywords it can do its
          own parallel processing using the `parallel' option.
        support: none

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: since this action should just query the target system info it always runs
          in check mode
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
        details: The action plugin should be able to automatically select the specific platform
          modules automatically or can be configured manually
        platforms: all
        support: N/A

[1mNOTES:[0m
      * This is mostly a wrapper around other fact gathering
        modules.
      * Options passed into this action must be supported by all
        the underlying fact modules configured.
      * If using `gather_timeout' and parallel execution, it
        will limit the total execution time of modules that do
        not accept `gather_timeout' themselves.
      * Facts returned by each module will be merged, conflicts
        will favor 'last merged'. Order is not guaranteed, when
        doing parallel gathering on multiple modules.

[1mAUTHOR[0m: Ansible Core Team

[1mEXAMPLES:[0m
# Display facts from all hosts and store them indexed by hostname at /tmp/facts.
# ansible all -m ansible.builtin.gather_facts --tree /tmp/facts

