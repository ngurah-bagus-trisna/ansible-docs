> MODULE [1mansible.builtin.script[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/script.py)

  The ansible.builtin.script module takes the script name followed by
  a list of space-delimited arguments.
  Either a free-form command or `cmd' parameter is required, see the
  examples.
  The local script at the path will be transferred to the remote node
  and then executed.
  The given script will be processed through the shell environment on
  the remote node.
  This module does not require Python on the remote system, much like
  the ansible.builtin.raw module.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   chdir   Change into this directory on the remote node before
           running the script.
        default: null
        type: str

   cmd     Path to the local script to run followed by optional
           arguments.
        default: null
        type: str

   creates  A filename on the remote node, when it already exists,
            this step will [1mnot[0m be run.
        default: null
        type: str

   decrypt  This option controls the auto-decryption of source files
            using vault.
        default: true
        type: bool

   executable  Name or path of an executable to invoke the script
               with.
        default: null
        type: str

   free_form  Path to the local script file followed by optional
              arguments.
        default: null
        type: str

   removes  A filename on the remote node, when it does not exist,
            this step will [1mnot[0m be run.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: while the script itself is arbitrary and cannot be subject to the check mode
          semantics it adds `creates'/`removes' options as a workaround
        support: partial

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

        [4msafe_file_operations:[0m
        description: Uses Ansible's strict file operation functions to ensure proper permissions
          and avoid data corruption
        support: none

        [4mvault:[0m
        description: Can automatically decrypt Ansible vaulted files
        support: full

[1mNOTES:[0m
      * It is usually preferable to write Ansible modules rather
        than pushing scripts. Convert your script to an Ansible
        module for bonus points!
      * The [ansible.builtin.ssh] connection plugin will force
        pseudo-tty allocation via `-tt' when scripts are
        executed. Pseudo-ttys do not have a stderr channel and
        all stderr is sent to stdout. If you depend on separated
        stdout and stderr result keys, please switch to a set of
        tasks that comprises ansible.builtin.copy with
        ansible.builtin.command instead of using
        ansible.builtin.script.
      * If the path to the local script contains spaces, it
        needs to be quoted.
      * This module is also supported for Windows targets.
      * If the script returns non-UTF-8 data, it must be encoded
        to avoid issues. One option is to pipe the output
        through `base64'.

[1mSEE ALSO:[0m
      * Module ansible.builtin.shell
           The official documentation on the
           ansible.builtin.shell module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/shell_module.html
      * Module ansible.windows.win_shell

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Run a script with arguments (free form)
  ansible.builtin.script: /some/local/script.sh --some-argument 1234

- name: Run a script with arguments (using 'cmd' parameter)
  ansible.builtin.script:
    cmd: /some/local/script.sh --some-argument 1234

- name: Run a script only if file.txt does not exist on the remote node
  ansible.builtin.script: /some/local/create_file.sh --some-argument 1234
  args:
    creates: /the/created/file.txt

- name: Run a script only if file.txt exists on the remote node
  ansible.builtin.script: /some/local/remove_file.sh --some-argument 1234
  args:
    removes: /the/removed/file.txt

- name: Run a script using an executable in a non-system path
  ansible.builtin.script: /some/local/script
  args:
    executable: /some/remote/executable

- name: Run a script using an executable in a system path
  ansible.builtin.script: /some/local/script.py
  args:
    executable: python3

- name: Run a Powershell script on a Windows host
  script: subdirectories/under/path/with/your/playbook/script.ps1

