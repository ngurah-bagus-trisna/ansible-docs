> MODULE [1mansible.builtin.command[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/command.py)

  The ansible.builtin.command module takes the command name followed
  by a list of space-delimited arguments.
  The given command will be executed on all selected nodes.
  The command(s) will not be processed through the shell, so
  operations like `"*"', `"<"', `">"', `"|"', `";"' and `"&"' will not
  work. Also, environment variables are resolved via Python, not
  shell, see `expand_argument_vars' and are left unchanged if not
  matched. Use the ansible.builtin.shell module if you need these
  features.
  To create `command' tasks that are easier to read than the ones
  using space-delimited arguments, pass parameters using the `args'
  task keyword
  <https://docs.ansible.com/ansible/latest/reference_appendices/playbooks_keywords.html#task>
  or use `cmd' parameter.
  Either a free form command or `cmd' parameter is required, see the
  examples.
  For Windows targets, use the ansible.windows.win_command module
  instead.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   argv    Passes the command as a list rather than a string.
           Use `argv' to avoid quoting values that would otherwise be
           interpreted incorrectly (for example "user name").
           Only the string (free form) or the list (argv) form can be
           provided, not both.  One or the other must be provided.
        default: null
        elements: str
        type: list

   chdir   Change into this directory before running the command.
        default: null
        type: path

   cmd     The command to run.
        default: null
        type: str

   creates  A filename or (since 2.0) glob pattern. If a matching file
            already exists, this step [1mwill not[0m be run.
            This is checked before `removes' is checked.
        default: null
        type: path

   expand_argument_vars  Expands the arguments that are variables, for
                         example `$HOME' will be expanded before being
                         passed to the command to run.
                         If a variable is not matched, it is left
                         unchanged, unlike shell substitution which
                         would remove it.
                         Set to `false' to disable expansion and treat
                         the value as a literal argument.
        default: true
        type: bool

   free_form  The command module takes a free form string as a command
              to run.
              There is no actual parameter named `free_form'.
        default: null

   removes  A filename or (since 2.0) glob pattern. If a matching file
            exists, this step [1mwill[0m be run.
            This is checked after `creates' is checked.
        default: null
        type: path

   stdin   Set the stdin of the command directly to the specified
           value.
        default: null
        type: str

   stdin_add_newline  If set to `true', append a newline to stdin
                      data.
        default: true
        type: bool

   strip_empty_ends  Strip empty lines from the end of stdout/stderr
                     in result.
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
      * If you want to run a command through the shell (say you
        are using `<', `>', `|', and so on), you actually want
        the ansible.builtin.shell module instead. Parsing shell
        metacharacters can lead to unexpected commands being
        executed if quoting is not done correctly so it is more
        secure to use the ansible.builtin.command module when
        possible.
      * `creates', `removes', and `chdir' can be specified after
        the command. For instance, if you only want to run a
        command if a certain file does not exist, use this.
      * Check mode is supported when passing `creates' or
        `removes'. If running in check mode and either of these
        are specified, the module will check for the existence
        of the file and report the correct changed status. If
        these are not supplied, the task will be skipped.
      * The `executable' parameter is removed since version 2.4.
        If you have a need for this parameter, use the
        ansible.builtin.shell module instead.
      * For Windows targets, use the ansible.windows.win_command
        module instead.
      * For rebooting systems, use the ansible.builtin.reboot or
        ansible.windows.win_reboot module.
      * If the command returns non UTF-8 data, it must be
        encoded to avoid issues. This may necessitate using
        ansible.builtin.shell so the output can be piped through
        `base64'.

[1mSEE ALSO:[0m
      * Module ansible.builtin.raw
           The official documentation on the ansible.builtin.raw
           module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/raw_module.html
      * Module ansible.builtin.script
           The official documentation on the
           ansible.builtin.script module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/script_module.html
      * Module ansible.builtin.shell
           The official documentation on the
           ansible.builtin.shell module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/shell_module.html
      * Module ansible.windows.win_command

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Return motd to registered var
  ansible.builtin.command: cat /etc/motd
  register: mymotd

# free-form (string) arguments, all arguments on one line
- name: Run command if /path/to/database does not exist (without 'args')
  ansible.builtin.command: /usr/bin/make_database.sh db_user db_name creates=/path/to/database

# free-form (string) arguments, some arguments on separate lines with the 'args' keyword
# 'args' is a task keyword, passed at the same level as the module
- name: Run command if /path/to/database does not exist (with 'args' keyword)
  ansible.builtin.command: /usr/bin/make_database.sh db_user db_name
  args:
    creates: /path/to/database

# 'cmd' is module parameter
- name: Run command if /path/to/database does not exist (with 'cmd' parameter)
  ansible.builtin.command:
    cmd: /usr/bin/make_database.sh db_user db_name
    creates: /path/to/database

- name: Change the working directory to somedir/ and run the command as db_owner if /path/to/database does not exist
  ansible.builtin.command: /usr/bin/make_database.sh db_user db_name
  become: yes
  become_user: db_owner
  args:
    chdir: somedir/
    creates: /path/to/database

# argv (list) arguments, each argument on a separate line, 'args' keyword not necessary
# 'argv' is a parameter, indented one level from the module
- name: Use 'argv' to send a command as a list - leave 'command' empty
  ansible.builtin.command:
    argv:
      - /usr/bin/make_database.sh
      - Username with whitespace
      - dbname with whitespace
    creates: /path/to/database

- name: Run command using argv with mixed argument formats
  ansible.builtin.command:
    argv:
      - /path/to/binary
      - -v
      - --debug
      - --longopt
      - value for longopt
      - --other-longopt=value for other longopt
      - positional

- name: Safely use templated variable to run command. Always use the quote filter to avoid injection issues
  ansible.builtin.command: cat {{ myfile|quote }}
  register: myoutput

[1mRETURN VALUES:[0m

   cmd     The command executed by the task.
        returned: always
        sample: [echo, hello]
        type: list

   delta   The command execution delta time.
        returned: always
        sample: '0:00:00.001529'
        type: str

   end     The command execution end time.
        returned: always
        sample: '2017-09-29 22:03:48.084657'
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
        sample: '2017-09-29 22:03:48.083128'
        type: str

   stderr  The command standard error.
        returned: always
        sample: 'ls cannot access foo: No such file or directory'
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

