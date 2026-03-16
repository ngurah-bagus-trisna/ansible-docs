> MODULE [1mansible.builtin.meta[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/meta.py)

  Meta tasks are a special kind of task which can influence Ansible
  internal execution or state.
  Meta tasks can be used anywhere within your playbook.
  This module is also supported for Windows targets.

[1mOPTIONS[0m (red indicates it is required):

   [1mfree_form[0m  This module takes a free form command, as a string.
              There is not an actual option named "free form".  See
              the examples!
              `flush_handlers' makes Ansible run any handler tasks
              which have thus far been notified. Ansible inserts these
              tasks internally at certain points to implicitly trigger
              handler runs (after pre/post tasks, the final role
              execution, and the main tasks section of your plays).
              `refresh_inventory' (added in Ansible 2.0) forces the
              reload of the inventory, which in the case of dynamic
              inventory scripts means they will be re-executed. If the
              dynamic inventory script is using a cache, Ansible
              cannot know this and has no way of refreshing it (you
              can disable the cache or, if available for your specific
              inventory datasource (for example [amazon.aws.aws_ec2]),
              you can use the an inventory plugin instead of an
              inventory script). This is mainly useful when additional
              hosts are created and users wish to use them instead of
              using the ansible.builtin.add_host module.
              Note that neither `refresh_inventory' nor the
              ansible.builtin.add_host add hosts to the hosts the
              current play iterates over. However, if needed, you can
              explicitly delegate tasks to new hosts with
              `delegate_to'. Generally, `delegate_to' can be used
              against hosts regardless of whether they are in the
              inventory or not, as long as the value supplied is
              sufficient for the connection plugin to access the host.
              `noop' (added in Ansible 2.0) This literally does
              'nothing'. It is mainly used internally and not
              recommended for general use.
              `clear_facts' (added in Ansible 2.1) causes the gathered
              facts for the hosts specified in the play's list of
              hosts to be cleared, including the fact cache.
              `clear_host_errors' (added in Ansible 2.1) clears the
              failed state (if any) from hosts specified in the play's
              list of hosts. This will make them available for
              targetting in subsequent plays, but not continue
              execution in the current play.
              `end_play' (added in Ansible 2.2) causes the play to end
              without failing the host(s). Note that this affects all
              hosts.
              `reset_connection' (added in Ansible 2.3) interrupts a
              persistent connection (i.e. ssh + control persist)
              `end_host' (added in Ansible 2.8) is a per-host
              variation of `end_play'. Causes the play to end for the
              current host without failing it.
              `end_batch' (added in Ansible 2.12) causes the current
              batch (see `serial') to end without failing the host(s).
              Note that with `serial=0' or undefined this behaves the
              same as `end_play'.
              `end_role' (added in Ansible 2.18) causes the currently
              executing role to end without failing the host(s).
              Effectively all tasks from within a role after
              `end_role' is executed are ignored. Since handlers live
              in a global, play scope, all handlers added via the role
              are unaffected and are still executed if notified. It is
              an error to call `end_role' from outside of a role or
              from a handler. Note that `end_role' does not have an
              effect to the parent roles or roles that depend (via
              dependencies in meta/main.yml) on a role executing
              `end_role'.
        choices: [clear_facts, clear_host_errors, end_host, end_play, flush_handlers, noop, refresh_inventory,
          reset_connection, end_batch, end_role]

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: none

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        details: Some of the subactions ignore the host loop, see the description above for
          each specific action for the exceptions
        support: partial

        [4mbypass_task_loop:[0m
        description: These tasks ignore the `loop' and `with_' keywords
        details: Most of the subactions ignore the task loop, see the description above for
          each specific action for the exceptions
        support: partial

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: While these actions don't modify the targets directly they do change possible
          states of the target within the run
        support: partial

        [4mdelegation:[0m
        description: Can be used in conjunction with delegate_to and related keywords
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mignore_conditional:[0m
        description: The action is not subject to conditional execution so it will ignore
          the `when:' keyword
        details: Only some options support conditionals and when they do they act 'bypassing
          the host loop', taking the values from first available host
        support: partial

        [4mconnection:[0m
        description: Uses the target's configured connection information to execute code on
          it
        details: Most options in this action do not use a connection, except `reset_connection'
          which still does not connect to the remote
        support: partial

        [4muntil:[0m
        description: Denotes if this action obeys until/retry/poll keywords
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: all
        support: N/A

        [4mbecome:[0m
        description: Is usable alongside become keywords
        support: none

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

        [4mcore:[0m
        description: This is a 'core engine' feature and is not implemented like most task
          actions, so it is not overridable in any way via the plugin system.
        support: full

        [4mtags:[0m
        description: Allows for the 'tags' keyword to control the selection of this action
          for execution
        support: full

[1mNOTES:[0m
      * `clear_facts' will remove the persistent facts from
        ansible.builtin.set_fact using `cacheable=True' (of
        module ansible.builtin.set_fact), but not the current
        host variable it creates for the current run.
      * Skipping ansible.builtin.meta tasks with tags is not
        supported before Ansible 2.11.

[1mSEE ALSO:[0m
      * Module ansible.builtin.assert
           The official documentation on the
           ansible.builtin.assert module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/assert_module.html
      * Module ansible.builtin.fail
           The official documentation on the
           ansible.builtin.fail module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/fail_module.html

[1mAUTHOR[0m: Ansible Core Team

[1mEXAMPLES:[0m
# Example showing flushing handlers on demand, not at end of play
- ansible.builtin.template:
    src: new.j2
    dest: /etc/config.txt
  notify: myhandler

- name: Force all notified handlers to run at this point, not waiting for normal sync points
  ansible.builtin.meta: flush_handlers

# Example showing how to refresh inventory during play
- name: Reload inventory, useful with dynamic inventories when play makes changes to the existing hosts
  cloud_guest:            # this is fake module
    name: newhost
    state: present

- name: Refresh inventory to ensure new instances exist in inventory
  ansible.builtin.meta: refresh_inventory

# Example showing how to clear all existing facts of targeted hosts
- name: Clear gathered facts from all currently targeted hosts
  ansible.builtin.meta: clear_facts

# Example showing how to continue using a failed target, for the next play
- name: Bring host back to play after failure
  ansible.builtin.copy:
    src: file
    dest: /etc/file
  remote_user: imightnothavepermission

- ansible.builtin.meta: clear_host_errors

# Example showing how to reset an existing connection
- ansible.builtin.user:
    name: '{{ ansible_user }}'
    groups: input

- name: Reset ssh connection to allow user changes to affect 'current login user'
  ansible.builtin.meta: reset_connection

# Example showing how to end the play for specific targets
- name: End the play for hosts that run CentOS 6
  ansible.builtin.meta: end_host
  when:
  - ansible_distribution == 'CentOS'
  - ansible_distribution_major_version == '6'

