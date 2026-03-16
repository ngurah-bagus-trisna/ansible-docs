> MODULE [1mansible.builtin.shell[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/shell.py)

  The ansible.builtin.shell module takes the command name followed by
  a list of space-delimited arguments.
  Either a free form command or `cmd' parameter is required, see the
  examples.
  It is almost exactly like the ansible.builtin.command module but
  runs the command through a shell (`/bin/sh') on the remote node.
  For Windows targets, use the ansible.windows.win_shell module
  instead.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   chdir   Change into this directory before running the command.
        default: null
        type: path

   cmd     The command to run followed by optional arguments.
        default: null
        type: str

   creates  A filename, when it already exists, this step will
            [1mnot[0m be run.
        default: null
        type: path

   executable  Change the shell used to execute the command.
               This expects an absolute path to the executable.
        default: null
        type: path

   free_form  The shell module takes a free form command to run, as a
              string.
              There is no actual parameter named 'free form'.
              See the examples on how to use this module.
        default: null
        type: str

   removes  A filename, when it does not exist, this step will
            [1mnot[0m be run.
        default: null
        type: path

   stdin   Set the stdin of the command directly to the specified
           value.
        default: null
        type: str

   stdin_add_newline  Whether to append a newline to stdin data.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: while the command itself is arbitrary and cannot be subject to the check
          mode semantics it adds `creates'/`removes' options as a workaround
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: full

        [4mraw:[0m
        description: Indicates if an action takes a 'raw' or 'free form' string as an option
          and has it's own special parsing of it
        support: full

[1mNOTES:[0m
      * If you want to execute a command securely and
        predictably, it may be better to use the
        ansible.builtin.command module instead. Best practices
        when writing playbooks will follow the trend of using
        ansible.builtin.command unless the ansible.builtin.shell
        module is explicitly required. When running ad-hoc
        commands, use your best judgement.
      * To sanitize any variables passed to the shell module,
        you should use `{{ var | quote }}' instead of just `{{
        var }}' to make sure they do not include evil things
        like semicolons.
      * An alternative to using inline shell scripts with this
        module is to use the ansible.builtin.script module
        possibly together with the ansible.builtin.template
        module.
      * For rebooting systems, use the ansible.builtin.reboot or
        ansible.windows.win_reboot module.
      * If the command returns non UTF-8 data, it must be
        encoded to avoid issues. One option is to pipe the
        output through `base64'.

[1mSEE ALSO:[0m
      * Module ansible.builtin.command
           The official documentation on the
           ansible.builtin.command module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/command_module.html
      * Module ansible.builtin.raw
           The official documentation on the ansible.builtin.raw
           module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/raw_module.html
      * Module ansible.builtin.script
           The official documentation on the
           ansible.builtin.script module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/script_module.html
      * Module ansible.windows.win_shell

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Execute the command in remote shell; stdout goes to the specified file on the remote
  ansible.builtin.shell: somescript.sh >> somelog.txt

- name: Change the working directory to somedir/ before executing the command
  ansible.builtin.shell: somescript.sh >> somelog.txt
  args:
    chdir: somedir/

# You can also use the 'args' form to provide the options.
- name: This command will change the working directory to somedir/ and will only run when somedir/somelog.txt doesn't exist
  ansible.builtin.shell: somescript.sh >> somelog.txt
  args:
    chdir: somedir/
    creates: somelog.txt

# You can also use the 'cmd' parameter instead of free form format.
- name: This command will change the working directory to somedir/
  ansible.builtin.shell:
    cmd: ls -l | grep log
    chdir: somedir/

- name: Run a command that uses non-posix shell-isms (in this example /bin/sh doesn't handle redirection and wildcards together but bash does)
  ansible.builtin.shell: cat < /tmp/*txt
  args:
    executable: /bin/bash

- name: Run a command using a templated variable (always use quote filter to avoid injection)
  ansible.builtin.shell: cat {{ myfile|quote }}

# You can use shell to run other executables to perform actions inline
- name: Run expect to wait for a successful PXE boot via out-of-band CIMC
  ansible.builtin.shell: |
    set timeout 300
    spawn ssh admin@{{ cimc_host }}

    expect "password:"
    send "{{ cimc_password }}\n"

    expect "\n{{ cimc_name }}"
    send "connect host\n"

    expect "pxeboot.n12"
    send "\n"

    exit 0
  args:
    executable: /usr/bin/expect
  delegate_to: localhost

[1mRETURN VALUES:[0m

   cmd     The command executed by the task.
        returned: always
        sample: rabbitmqctl join_cluster rabbit@master
        type: str

   delta   The command execution delta time.
        returned: always
        sample: '0:00:00.325771'
        type: str

   end     The command execution end time.
        returned: always
        sample: '2016-02-25 09:18:26.755339'
        type: str

   msg     changed
        returned: always
        sample: true
        type: bool

   rc      The command return code (0 means success).
        returned: always
        sample: 0
        type: int

   start   The command execution start time.
        returned: always
        sample: '2016-02-25 09:18:26.429568'
        type: str

   stderr  The command standard error.
        returned: always
        sample: 'ls: cannot access foo: No such file or directory'
        type: str

   stderr_lines  The command standard error split in lines.
        returned: always
        sample: [{u'ls cannot access foo: No such file or directory'}, "u'ls \u2026'"]
        type: list

   stdout  The command standard output.
        returned: always
        sample: "Clustering node rabbit@slave1 with rabbit@master \u2026"
        type: str

   stdout_lines  The command standard output split in lines.
        returned: always
        sample: ["u'Clustering node rabbit@slave1 with rabbit@master \u2026'"]
        type: list

