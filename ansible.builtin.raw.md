> MODULE [1mansible.builtin.raw[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/raw.py)

  Executes a low-down and dirty SSH command, not going through the
  module subsystem.
  This is useful and should only be done in a few cases. A common case
  is installing `python' on a system without python installed by
  default. Another is speaking to any devices such as routers that do
  not have any Python installed. In any other case, using the
  ansible.builtin.shell or ansible.builtin.command module is much more
  appropriate.
  Arguments given to `raw' are run directly through the configured
  remote shell.
  Standard output, error output and return code are returned when
  available.
  There is no change handler support for this module.
  This module does not require python on the remote system, much like
  the ansible.builtin.script module.
  This module is also supported for Windows targets.
  If the command returns non UTF-8 data, it must be encoded to avoid
  issues. One option is to pipe the output through `base64'.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   executable  Change the shell used to execute the command. Should be
               an absolute path to the executable.
               When using privilege escalation (`become') a default
               shell will be assigned if one is not provided as
               privilege escalation requires a shell.
        default: null

   [1mfree_form[0m  The raw module takes a free form command to run.
              There is no parameter actually named 'free form'; see
              the examples!

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        details: This action is one of the few that requires no Python on the remote as it
          passes the command directly into the connection string
        platforms: all
        support: N/A

        [4mraw:[0m
        description: Indicates if an action takes a 'raw' or 'free form' string as an option
          and has it's own special parsing of it
        support: full

[1mNOTES:[0m
      * If using raw from a playbook, you may need to disable
        fact gathering using `gather_facts: no' if you're using
        `raw' to bootstrap python onto the machine.
      * If you want to execute a command securely and
        predictably, it may be better to use the
        ansible.builtin.command or ansible.builtin.shell modules
        instead.
      * The `environment' keyword does not work with raw
        normally, it requires a shell which means it only works
        if `executable' is set or using the module with
        privilege escalation (`become').

[1mSEE ALSO:[0m
      * Module ansible.builtin.command
           The official documentation on the
           ansible.builtin.command module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/command_module.html
      * Module ansible.builtin.shell
           The official documentation on the
           ansible.builtin.shell module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/shell_module.html
      * Module ansible.windows.win_command
      * Module ansible.windows.win_shell

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Bootstrap a host without Python installed
  ansible.builtin.raw: dnf install -y python3 python3-libdnf

- name: Run a command that uses non-posix shell-isms (in this example /bin/sh doesn't handle redirection and wildcards together but bash does)
  ansible.builtin.raw: cat < /tmp/*txt
  args:
    executable: /bin/bash

- name: Safely use templated variables. Always use quote filter to avoid injection issues.
  ansible.builtin.raw: "{{ package_mgr|quote }} {{ pkg_flags|quote }} install {{ python|quote }}"

- name: List user accounts on a Windows system
  ansible.builtin.raw: Get-WmiObject -Class Win32_UserAccount

