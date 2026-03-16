> MODULE [1mansible.builtin.copy[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/copy.py)

  The ansible.builtin.copy module copies a file or a directory
  structure from the local or remote machine to a location on the
  remote machine. File system meta-information (permissions,
  ownership, etc.) may be set, even when the file or directory already
  exists on the target system. Some meta-information may be copied on
  request.
  Get meta-information with the ansible.builtin.stat module.
  Set meta-information with the ansible.builtin.file module.
  Use the ansible.builtin.fetch module to copy files from remote
  locations to the local box.
  If you need variable interpolation in copied files, use the
  ansible.builtin.template module. Using a variable with the `content'
  parameter produces unpredictable results.
  For Windows targets, use the ansible.windows.win_copy module
  instead.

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

   backup  Create a backup file including the timestamp information so
           you can get the original file back if you somehow clobbered
           it incorrectly.
        default: false
        type: bool

   checksum  SHA1 checksum of the file being transferred.
             Used to validate that the copy of the file was
             successful.
             If this is not provided, ansible will use the local
             calculated checksum of the src file.
        default: null
        type: str

   content  When used instead of `src', sets the contents of a file
            directly to the specified value.
            Works only when `dest' is a file. Creates the file if it
            does not exist.
            For advanced formatting or if `content' contains a
            variable, use the ansible.builtin.template module.
        default: null
        type: str

   decrypt  This option controls the auto-decryption of source files
            using vault.
        default: true
        type: bool

   [1mdest[0m    Remote absolute path where the file should be copied to.
           If `src' is a directory, this must be a directory too.
           If `dest' is a non-existent path and if either `dest' ends
           with `/' or `src' is a directory, `dest' is created.
           If `dest' is a relative path, the starting directory is
           determined by the remote host.
           If `src' and `dest' are files, the parent directory of
           `dest' is not created and the task fails if it does not
           already exist.
        type: path

   directory_mode  Set the access permissions of newly created
                   directories to the given mode. Permissions on
                   existing directories do not change.
                   See `mode' for the syntax of accepted values.
                   The target system's defaults determine permissions
                   when this parameter is not set.
        default: null
        type: raw

   follow  This flag indicates that filesystem links in the
           destination, if they exist, should be followed.
        default: false
        type: bool

   force   Influence whether the remote file must always be replaced.
           If `true', the remote file will be replaced when contents
           are different than the source.
           If `false', the file will only be transferred if the
           destination does not exist.
        default: true
        type: bool

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   local_follow  This flag indicates that filesystem links in the
                 source tree, if they exist, should be followed.
        default: null
        type: bool

   mode    The permissions of the destination file or directory.
           For those used to `/usr/bin/chmod' remember that modes are
           actually octal numbers. You must either add a leading zero
           so that Ansible's YAML parser knows it is an octal number
           (like `0644' or `01777') or quote it (like `'644'' or
           `'1777'') so Ansible receives a string and can do its own
           conversion from string into number. Giving Ansible a number
           without following one of these rules will end up with a
           decimal number which will have unexpected results.
           As of Ansible 1.8, the mode may be specified as a symbolic
           mode (for example, `u+rwx' or `u=rw,g=r,o=r').
           As of Ansible 2.3, the mode may also be the special string
           `preserve'.
           `preserve' means that the file will be given the same
           permissions as the source file.
           When doing a recursive copy, see also `directory_mode'.
           If `mode' is not specified and the destination file
           [1mdoes not[0m exist, the default `umask' on the system
           will be used when setting the mode for the newly created
           file.
           If `mode' is not specified and the destination file
           [1mdoes[0m exist, the mode of the existing file will be
           used.
           Specifying `mode' is the best way to ensure files are
           created with the correct permissions. See CVE-2020-1736 for
           further details.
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

   remote_src  Influence whether `src' needs to be transferred or
               already is present remotely.
               If `false', it will search for `src' on the controller
               node.
               If `true', it will search for `src' on the managed
               (remote) node.
               `remote_src' supports recursive copying as of version
               2.8.
               `remote_src' only works with `mode=preserve' as of
               version 2.6.
               Auto-decryption of files does not work when
               `remote_src=yes'.
        default: false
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

   src     Local path to a file to copy to the remote server.
           This can be absolute or relative.
           If path is a directory, it is copied recursively. In this
           case, if path ends with `/', only inside contents of that
           directory are copied to destination. Otherwise, if it does
           not end with `/', the directory itself with all contents is
           copied. This behavior is similar to the `rsync' command
           line tool.
        default: null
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

   validate  The validation command to run before copying the updated
             file into the final destination.
             A temporary file path is used to validate, passed in
             through `%s' which must be present as in the examples
             below.
             Also, the command is passed securely so shell features
             such as expansion and pipes will not work.
             For an example on how to handle more complex validation
             than what this option provides, see handling complex
             validation.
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

[1mNOTES:[0m
      * The ansible.builtin.copy module recursively copy
        facility does not scale to lots (>hundreds) of files.

[1mSEE ALSO:[0m
      * Module ansible.builtin.assemble
           The official documentation on the
           ansible.builtin.assemble module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/assemble_module.html
      * Module ansible.builtin.fetch
           The official documentation on the
           ansible.builtin.fetch module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/fetch_module.html
      * Module ansible.builtin.file
           The official documentation on the
           ansible.builtin.file module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/file_module.html
      * Module ansible.builtin.template
           The official documentation on the
           ansible.builtin.template module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/template_module.html
      * Module ansible.posix.synchronize
      * Module ansible.windows.win_copy

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Copy file with owner and permissions
  ansible.builtin.copy:
    src: /srv/myfiles/foo.conf
    dest: /etc/foo.conf
    owner: foo
    group: foo
    mode: '0644'

- name: Copy file with owner and permission, using symbolic representation
  ansible.builtin.copy:
    src: /srv/myfiles/foo.conf
    dest: /etc/foo.conf
    owner: foo
    group: foo
    mode: u=rw,g=r,o=r

- name: Another symbolic mode example, adding some permissions and removing others
  ansible.builtin.copy:
    src: /srv/myfiles/foo.conf
    dest: /etc/foo.conf
    owner: foo
    group: foo
    mode: u+rw,g-wx,o-rwx

- name: Copy a new "ntp.conf" file into place, backing up the original if it differs from the copied version
  ansible.builtin.copy:
    src: /mine/ntp.conf
    dest: /etc/ntp.conf
    owner: root
    group: root
    mode: '0644'
    backup: yes

- name: Copy a new "sudoers" file into place, after passing validation with visudo
  ansible.builtin.copy:
    src: /mine/sudoers
    dest: /etc/sudoers
    validate: /usr/sbin/visudo -csf %s

- name: Copy a "sudoers" file on the remote machine for editing
  ansible.builtin.copy:
    src: /etc/sudoers
    dest: /etc/sudoers.edit
    remote_src: yes
    validate: /usr/sbin/visudo -csf %s

- name: Copy using inline content
  ansible.builtin.copy:
    content: '# This file was moved to /etc/other.conf'
    dest: /etc/mine.conf

- name: If follow=yes, /path/to/file will be overwritten by contents of foo.conf
  ansible.builtin.copy:
    src: /etc/foo.conf
    dest: /path/to/link  # link to /path/to/file
    follow: yes

- name: If follow=no, /path/to/link will become a file and be overwritten by contents of foo.conf
  ansible.builtin.copy:
    src: /etc/foo.conf
    dest: /path/to/link  # link to /path/to/file
    follow: no

[1mRETURN VALUES:[0m

   backup_file  Name of backup file created.
        returned: changed and if backup=yes
        sample: /path/to/file.txt.2015-02-12@22:09~
        type: str

   checksum  SHA1 checksum of the file after running copy.
        returned: success
        sample: 6e642bb8dd5c2e027bf21dd923337cbb4214f827
        type: str

   dest    Destination file/path.
        returned: success
        sample: /path/to/file.txt
        type: str

   gid     Group id of the file, after execution.
        returned: success
        sample: 100
        type: int

   group   Group of the file, after execution.
        returned: success
        sample: httpd
        type: str

   md5sum  MD5 checksum of the file after running copy.
        returned: when supported
        sample: 2a5aeecc61dc98c4d780b14b330e3282
        type: str

   mode    Permissions of the target, after execution.
        returned: success
        sample: '0644'
        type: str

   owner   Owner of the file, after execution.
        returned: success
        sample: httpd
        type: str

   size    Size of the target, after execution.
        returned: success
        sample: 1220
        type: int

   src     Source file used for the copy on the target machine.
        returned: changed
        sample: /home/httpd/.ansible/tmp/ansible-tmp-1423796390.97-147729857856000/source
        type: str

   state   State of the target, after execution.
        returned: success
        sample: file
        type: str

   uid     Owner id of the file, after execution.
        returned: success
        sample: 100
        type: int

