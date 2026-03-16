> MODULE [1mansible.builtin.fetch[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/fetch.py)

  This module works like ansible.builtin.copy, but in reverse.
  It is used for fetching files from remote machines and storing them
  locally in a file tree, organized by hostname.
  Files that already exist at `dest' will be overwritten if they are
  different than the `src'.
  This module is also supported for Windows targets.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   [1mdest[0m    A directory to save the file into.
           For example, if `dest=/backup', then `src=/etc/profile' on
           host `host.example.com', would save the file into
           `/backup/host.example.com/etc/profile'. The host name is
           based on the inventory name.

   fail_on_missing  When set to `true', the task will fail if the
                    remote file cannot be read for any reason.
                    Prior to Ansible 2.5, setting this would only fail
                    if the source file was missing.
                    The default was changed to `true' in Ansible 2.5.
        default: true
        type: bool

   flat    Allows you to override the default behavior of appending
           hostname/path/to/file to the destination.
           If `dest' ends with '/', it will use the basename of the
           source file, similar to the copy module.
           This can be useful if working with a single host, or if
           retrieving files that are uniquely named per host.
           If using multiple hosts with the same filename, the file
           will be overwritten for each host.
        default: false
        type: bool

   [1msrc[0m     The file on the remote system to fetch.
           This [4mmust[0m be a file, not a directory.
           Recursive fetching may be supported in a later release.

   validate_checksum  Verify that the source and destination checksums
                      match after the files are fetched.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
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
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix, windows
        support: N/A

        [4msafe_file_operations:[0m
        description: Uses Ansible's strict file operation functions to ensure proper permissions
          and avoid data corruption
        support: none

        [4mvault:[0m
        description: Can automatically decrypt Ansible vaulted files
        support: none

[1mNOTES:[0m
      * When running fetch with `become', the
        ansible.builtin.slurp module will also be used to fetch
        the contents of the file for determining the remote
        checksum. This effectively doubles the transfer size,
        and depending on the file size can consume all available
        memory on the remote or local hosts causing a
        `MemoryError'. Due to this it is advisable to run this
        module without `become' whenever possible.
      * Prior to Ansible 2.5 this module would not fail if
        reading the remote file was impossible unless
        `fail_on_missing' was set.
      * In Ansible 2.5 or later, playbook authors are encouraged
        to use `fail_when' or `ignore_errors' to get this
        ability. They may also explicitly set `fail_on_missing'
        to `false' to get the non-failing behaviour.

[1mSEE ALSO:[0m
      * Module ansible.builtin.copy
           The official documentation on the
           ansible.builtin.copy module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/copy_module.html
      * Module ansible.builtin.slurp
           The official documentation on the
           ansible.builtin.slurp module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/slurp_module.html

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Store file into /tmp/fetched/host.example.com/tmp/somefile
  ansible.builtin.fetch:
    src: /tmp/somefile
    dest: /tmp/fetched

- name: Specifying a path directly
  ansible.builtin.fetch:
    src: /tmp/somefile
    dest: /tmp/prefix-{{ inventory_hostname }}
    flat: yes

- name: Specifying a destination path
  ansible.builtin.fetch:
    src: /tmp/uniquefile
    dest: /tmp/special/
    flat: yes

- name: Storing in a path relative to the playbook
  ansible.builtin.fetch:
    src: /tmp/uniquefile
    dest: special/prefix-{{ inventory_hostname }}
    flat: yes

