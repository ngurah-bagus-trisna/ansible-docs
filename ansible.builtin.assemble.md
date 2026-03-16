> MODULE [1mansible.builtin.assemble[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/assemble.py)

  Assembles a configuration file from fragments.
  Often a particular program will take a single configuration file and
  does not support a `conf.d' style structure where it is easy to
  build up the configuration from multiple sources.
  ansible.builtin.assemble will take a directory of files that can be
  local or have already been transferred to the system, and
  concatenate them together to produce a destination file.
  Files are assembled in string sorting order.
  Puppet calls this idea [4mfragments[0m.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   attributes  The attributes the resulting filesystem object should
               have.
               To get supported flags look at the man page for
               `chattr' on the target system.
               This string should contain the attributes in the same
               order as the one displayed by `lsattr'.
               The `=' operator is assumed as default, otherwise `+'
               or `-' operators need to be included in the string.
        aliases: [attr]
        default: null
        type: str

   backup  Create a backup file (if `true'), including the timestamp
           information so you can get the original file back if you
           somehow clobbered it incorrectly.
        default: false
        type: bool

   decrypt  This option controls the auto-decryption of source files
            using vault.
        default: true
        type: bool

   delimiter  A delimiter to separate the file contents.
        default: null
        type: str

   [1mdest[0m    A file to create using the concatenation of all of the
           source files.
        type: path

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   ignore_hidden  A boolean that controls if files that start with a
                  `.' will be included or not.
        default: false
        type: bool

   mode    The permissions the resulting filesystem object should
           have.
           For those used to `/usr/bin/chmod' remember that modes are
           actually octal numbers. You must give Ansible enough
           information to parse them correctly. For consistent
           results, quote octal numbers (for example, `'644'' or
           `'1777'') so Ansible receives a string and can do its own
           conversion from string into number. Adding a leading zero
           (for example, `0755') works sometimes, but can fail in
           loops and some other circumstances.
           Giving Ansible a number without following either of these
           rules will end up with a decimal number which will have
           unexpected results.
           As of Ansible 1.8, the mode may be specified as a symbolic
           mode (for example, `u+rwx' or `u=rw,g=r,o=r').
           If `mode' is not specified and the destination filesystem
           object [1mdoes not[0m exist, the default `umask' on the
           system will be used when setting the mode for the newly
           created filesystem object.
           If `mode' is not specified and the destination filesystem
           object [1mdoes[0m exist, the mode of the existing
           filesystem object will be used.
           Specifying `mode' is the best way to ensure filesystem
           objects are created with the correct permissions. See
           CVE-2020-1736 for further details.
        default: null
        type: raw

   owner   Name of the user that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current user unless you
           are root, in which case it can preserve the previous
           ownership.
           Specifying a numeric username will be assumed to be a user
           ID and not a username. Avoid numeric usernames to avoid
           this confusion.
        default: null
        type: str

   regexp  Assemble files only if the given regular expression matches
           the filename.
           If not set, all files are assembled.
           Every `\' (backslash) must be escaped as `\\' to comply to
           YAML syntax.
           Uses Python regular expressions
           <https://docs.python.org/3/library/re.html>.
        default: null
        type: str

   remote_src  If `false', it will search for src at
               originating/master machine.
               If `true', it will go to the remote/target machine for
               the src.
        default: true
        type: bool

   selevel  The level part of the SELinux filesystem object context.
            This is the MLS/MCS attribute, sometimes known as the
            `range'.
            When set to `_default', it will use the `level' portion of
            the policy if available.
        default: null
        type: str

   serole  The role part of the SELinux filesystem object context.
           When set to `_default', it will use the `role' portion of
           the policy if available.
        default: null
        type: str

   setype  The type part of the SELinux filesystem object context.
           When set to `_default', it will use the `type' portion of
           the policy if available.
        default: null
        type: str

   seuser  The user part of the SELinux filesystem object context.
           By default it uses the `system' policy, where applicable.
           When set to `_default', it will use the `user' portion of
           the policy if available.
        default: null
        type: str

   [1msrc[0m     An already existing directory full of source files.
        type: path

   unsafe_writes  Influence when to use atomic operation to prevent
                  data corruption or inconsistent reads from the
                  target filesystem object.
                  By default this module uses atomic operations to
                  prevent data corruption or inconsistent reads from
                  the target filesystem objects, but sometimes systems
                  are configured or just broken in ways that prevent
                  this. One example is docker mounted filesystem
                  objects, which cannot be updated atomically from
                  inside the container and can only be written in an
                  unsafe manner.
                  This option allows Ansible to fall back to unsafe
                  methods of updating filesystem objects when atomic
                  operations fail (however, it doesn't force Ansible
                  to perform unsafe writes).
                  IMPORTANT! Unsafe writes are subject to race
                  conditions and can lead to data corruption.
        default: false
        type: bool

   validate  The validation command to run before copying into place.
             The path to the file to validate is passed in by `%s'
             which must be present as in the sshd example below.
             The command is passed securely so shell features like
             expansion and pipes won't work.
        default: null
        type: str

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
        platforms: posix
        support: N/A

        [4msafe_file_operations:[0m
        description: Uses Ansible's strict file operation functions to ensure proper permissions
          and avoid data corruption
        support: full

        [4mvault:[0m
        description: Can automatically decrypt Ansible vaulted files
        support: full
        version_added: '2.2'
        version_added_collection: ansible.builtin

[1mSEE ALSO:[0m
      * Module ansible.builtin.copy
           The official documentation on the
           ansible.builtin.copy module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/copy_module.html
      * Module ansible.builtin.template
           The official documentation on the
           ansible.builtin.template module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/template_module.html
      * Module ansible.windows.win_copy

[1mAUTHOR[0m: Stephen Fromm (@sfromm)

[1mEXAMPLES:[0m
- name: Assemble from fragments from a directory
  ansible.builtin.assemble:
    src: /etc/someapp/fragments
    dest: /etc/someapp/someapp.conf

- name: Insert the provided delimiter between fragments
  ansible.builtin.assemble:
    src: /etc/someapp/fragments
    dest: /etc/someapp/someapp.conf
    delimiter: '### START FRAGMENT ###'

- name: Assemble a new "sshd_config" file into place, after passing validation with sshd
  ansible.builtin.assemble:
    src: /etc/ssh/conf.d/
    dest: /etc/ssh/sshd_config
    validate: /usr/sbin/sshd -t -f %s

