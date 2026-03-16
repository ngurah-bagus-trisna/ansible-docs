> MODULE [1mansible.builtin.template[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/template.py)

  Templates are processed by the Jinja2 templating language
  <https://jinja.palletsprojects.com/en/stable/>.
  Documentation on the template formatting can be found in the
  Template Designer Documentation
  <https://jinja.palletsprojects.com/en/stable/templates/>.
  Additional variables listed below can be used in templates.
  `ansible_managed' (configurable via the `defaults' section of
  `ansible.cfg') contains a string which can be used to describe the
  template name, host, modification time of the template file and the
  owner uid.
  `template_host' contains the node name of the template's machine.
  `template_uid' is the numeric user id of the owner.
  `template_path' is the path of the template.
  `template_fullpath' is the absolute path of the template.
  `template_destpath' is the path of the template on the remote system
  (added in 2.8).
  `template_run_date' is the date that the template was rendered.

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

   block_end_string  The string marking the end of a block.
        default: '%}'
        type: str

   block_start_string  The string marking the beginning of a block.
        default: '{%'
        type: str

   comment_end_string  The string marking the end of a comment
                       statement.
        default: null
        type: str

   comment_start_string  The string marking the beginning of a comment
                         statement.
        default: null
        type: str

   [1mdest[0m    Location to render the template to on the remote machine.
        type: path

   follow  Determine whether symbolic links should be followed.
           When set to `true' symbolic links will be followed, if they
           exist.
           When set to `false' symbolic links will not be followed.
           Previous to Ansible 2.4, this was hardcoded as `true'.
        default: false
        type: bool

   force   Determine when the file is being transferred if the
           destination already exists.
           When set to `yes', replace the remote file when contents
           are different than the source.
           When set to `no', the file will only be transferred if the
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

   lstrip_blocks  Determine when leading spaces and tabs should be
                  stripped.
                  When set to `yes' leading spaces and tabs are
                  stripped from the start of a line to a block.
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

   newline_sequence  Specify the newline sequence to use for
                     templating files.
        choices: [\n, \r, \r\n]
        default: \n
        type: str

   output_encoding  Overrides the encoding used to write the template
                    file defined by `dest'.
                    It defaults to `utf-8', but any encoding supported
                    by python can be used.
                    The source template file must always be encoded
                    using `utf-8', for homogeneity.
        default: utf-8
        type: str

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

   [1msrc[0m     Path of a Jinja2 formatted template on the Ansible
           controller.
           This can be a relative or an absolute path.
           The file must be encoded with `utf-8' but `output_encoding'
           can be used to control the encoding of the output template.
        type: path

   trim_blocks  Determine when newlines should be removed from blocks.
                When set to `yes' the first newline after a block is
                removed (block, not variable tag!).
        default: true
        type: bool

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

   variable_end_string  The string marking the end of a print
                        statement.
        default: '}}'
        type: str

   variable_start_string  The string marking the beginning of a print
                          statement.
        default: '{{'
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

[1mNOTES:[0m
      * For Windows you can use ansible.windows.win_template
        which uses `\r\n' as `newline_sequence' by default.
      * The `jinja2_native' setting has no effect. Native types
        are never used in the ansible.builtin.template module
        which is by design used for generating text files. For
        working with templates and utilizing Jinja2 native types
        see the `jinja2_native' (of lookup plugin
        ansible.builtin.template) parameter of the
        [ansible.builtin.template] lookup.
      * Including a string that uses a date in the template will
        result in the template being marked 'changed' each time.
      * Since Ansible 0.9, templates are loaded with
        `trim_blocks=True'.
      * Also, you can override jinja2 settings by adding a
        special header to template file. that is
        `#jinja2:variable_start_string:'[%',
        variable_end_string:'%]', trim_blocks: False' which
        changes the variable interpolation markers to `[% var
        %]' instead of `{{ var }}'. This is the best way to
        prevent evaluation of things that look like, but should
        not be Jinja2.
      * To find Byte Order Marks in files, use `Format-Hex
        <file> -Count 16' on Windows, and use `od -a -t x1 -N 16
        <file>' on Linux.

[1mSEE ALSO:[0m
      * Module ansible.builtin.copy
           The official documentation on the
           ansible.builtin.copy module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/copy_module.html
      * Module ansible.windows.win_copy
      * Module ansible.windows.win_template

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan

[1mEXAMPLES:[0m
- name: Template a file to /etc/file.conf
  ansible.builtin.template:
    src: /mytemplates/foo.j2
    dest: /etc/file.conf
    owner: bin
    group: wheel
    mode: '0644'

- name: Template a file, using symbolic modes (equivalent to 0644)
  ansible.builtin.template:
    src: /mytemplates/foo.j2
    dest: /etc/file.conf
    owner: bin
    group: wheel
    mode: u=rw,g=r,o=r

- name: Copy a version of named.conf that is dependent on the OS. setype obtained by doing ls -Z /etc/named.conf on original file
  ansible.builtin.template:
    src: named.conf_{{ ansible_os_family }}.j2
    dest: /etc/named.conf
    group: named
    setype: named_conf_t
    mode: '0640'

- name: Create a DOS-style text file from a template
  ansible.builtin.template:
    src: config.ini.j2
    dest: /share/windows/config.ini
    newline_sequence: '\r\n'

- name: Copy a new sudoers file into place, after passing validation with visudo
  ansible.builtin.template:
    src: /mine/sudoers
    dest: /etc/sudoers
    validate: /usr/sbin/visudo -cf %s

- name: Update sshd configuration safely, avoid locking yourself out
  ansible.builtin.template:
    src: etc/ssh/sshd_config.j2
    dest: /etc/ssh/sshd_config
    owner: root
    group: root
    mode: '0600'
    validate: /usr/sbin/sshd -t -f %s
    backup: yes

[1mRETURN VALUES:[0m

   checksum  SHA1 checksum of the rendered file
        returned: always
        sample: 373296322247ab85d26d5d1257772757e7afd172
        type: str

   dest    Destination file/path, equal to the value passed to
           [4mdest[0m.
        returned: success
        sample: /path/to/file.txt
        type: str

   gid     Numeric id representing the group of the owner
        returned: success
        sample: 1003
        type: int

   group   Group name of owner
        returned: success
        sample: www-data
        type: str

   md5sum  MD5 checksum of the rendered file
        returned: changed
        sample: d41d8cd98f00b204e9800998ecf8427e
        type: str

   mode    Unix permissions of the file in octal representation as a
           string
        returned: success
        sample: 1755
        type: str

   owner   User name of owner
        returned: success
        sample: httpd
        type: str

   size    Size of the rendered file in bytes
        returned: success
        sample: 42
        type: int

   src     Source file used for the copy on the target machine.
        returned: changed
        sample: /home/httpd/.ansible/tmp/ansible-tmp-1423796390.97-147729857856000/source
        type: str

   uid     Numeric id representing the file owner
        returned: success
        sample: 1003
        type: int

