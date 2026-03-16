> MODULE [1mansible.builtin.lineinfile[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/lineinfile.py)

  This module ensures a particular line is in a file, or replace an
  existing line using a back-referenced regular expression.
  This is primarily useful when you want to change a single line in a
  file only.
  See the ansible.builtin.replace module if you want to change
  multiple, similar lines or check ansible.builtin.blockinfile if you
  want to insert/update/remove a block of lines in a file. For other
  cases, see the ansible.builtin.copy or ansible.builtin.template
  modules.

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

   backrefs  Used with `state=present'.
             If set, `line' can contain backreferences (both
             positional and named) that will get populated if the
             `regexp' matches.
             This parameter changes the operation of the module
             slightly; `insertbefore' and `insertafter' will be
             ignored, and if the `regexp' does not match anywhere in
             the file, the file will be left unchanged.
             If the `regexp' does match, the last matching line will
             be replaced by the expanded line parameter.
             Mutually exclusive with `search_string'.
        default: false
        type: bool

   backup  Create a backup file including the timestamp information so
           you can get the original file back if you somehow clobbered
           it incorrectly.
        default: false
        type: bool

   create  Used with `state=present'.
           If specified, the file will be created if it does not
           already exist.
           By default it will fail if the file is missing.
        default: false
        type: bool

   encoding  The character set in which the target file is encoded.
             For a list of available built-in encodings, see
             https://docs.python.org/3/library/codecs.html#standard-encodings
        default: utf-8
        type: str

   firstmatch  Used with `insertafter' or `insertbefore'.
               If set, `insertafter' and `insertbefore' will work with
               the first line that matches the given regular
               expression.
        default: false
        type: bool

   group   Name of the group that should own the filesystem object, as
           would be fed to `chown'.
           When left unspecified, it uses the current group of the
           current user unless you are root, in which case it can
           preserve the previous ownership.
        default: null
        type: str

   insertafter  Used with `state=present'.
                If specified, the line will be inserted after the last
                match of specified regular expression.
                If the first match is required, use(firstmatch=yes).
                A special value is available; `EOF' for inserting the
                line at the end of the file.
                If specified regular expression has no matches or no
                value is passed, `EOF' will be used instead.
                If `insertbefore' is set, default value `EOF' will be
                ignored.
                If regular expressions are passed to both `regexp' and
                `insertafter', `insertafter' is only honored if no
                match for `regexp' is found.
                May not be used with `backrefs' or `insertbefore'.
        default: null
        type: str

   insertbefore  Used with `state=present'.
                 If specified, the line will be inserted before the
                 last match of specified regular expression.
                 If the first match is required, use `firstmatch=yes'.
                 A value is available; `BOF' for inserting the line at
                 the beginning of the file.
                 If specified regular expression has no matches, the
                 line will be inserted at the end of the file.
                 If regular expressions are passed to both `regexp'
                 and `insertbefore', `insertbefore' is only honored if
                 no match for `regexp' is found.
                 May not be used with `backrefs' or `insertafter'.
        default: null
        type: str

   line    The line to insert/replace into the file.
           Required for `state=present'.
           If `backrefs' is set, may contain backreferences that will
           get expanded with the `regexp' capture groups if the regexp
           matches.
        aliases: [value]
        default: null
        type: str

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

   [1mpath[0m    The file to modify.
           Before Ansible 2.3 this option was only usable as `dest',
           `destfile' and `name'.
        aliases: [dest, destfile, name]
        type: path

   regexp  The regular expression to look for in every line of the
           file.
           For `state=present', the pattern to replace if found. Only
           the last line found will be replaced.
           For `state=absent', the pattern of the line(s) to remove.
           If the regular expression is not matched, the line will be
           added to the file in keeping with `insertbefore' or
           `insertafter' settings.
           When modifying a line the regexp should typically match
           both the initial state of the line as well as its state
           after replacement by `line' to ensure idempotence.
           Uses Python regular expressions. See
           https://docs.python.org/3/library/re.html.
        aliases: [regex]
        default: null
        type: str

   search_string  The literal string to look for in every line of the
                  file. This does not have to match the entire line.
                  For `state=present', the line to replace if the
                  string is found in the file. Only the last line
                  found will be replaced.
                  For `state=absent', the line(s) to remove if the
                  string is in the line.
                  If the literal expression is not matched, the line
                  will be added to the file in keeping with
                  `insertbefore' or `insertafter' settings.
                  Mutually exclusive with `backrefs' and `regexp'.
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

   state   Whether the line should be there or not.
        choices: [absent, present]
        default: present
        type: str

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
        support: none

[1mNOTES:[0m
      * As of Ansible 2.3, the `dest' option has been changed to
        `path' as default, but `dest' still works as well.

[1mSEE ALSO:[0m
      * Module ansible.builtin.blockinfile
           The official documentation on the
           ansible.builtin.blockinfile module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/blockinfile_module.html
      * Module ansible.builtin.copy
           The official documentation on the
           ansible.builtin.copy module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/copy_module.html
      * Module ansible.builtin.file
           The official documentation on the
           ansible.builtin.file module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/file_module.html
      * Module ansible.builtin.replace
           The official documentation on the
           ansible.builtin.replace module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/replace_module.html
      * Module ansible.builtin.template
           The official documentation on the
           ansible.builtin.template module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/template_module.html
      * Module community.windows.win_lineinfile

[1mAUTHOR[0m: Daniel Hokka Zakrissoni (@dhozac), Ahti Kitsik (@ahtik), Jose Angel Munoz (@imjoseangel)

[1mEXAMPLES:[0m
# NOTE: Before 2.3, option 'dest', 'destfile' or 'name' was used instead of 'path'
- name: Ensure SELinux is set to enforcing mode
  ansible.builtin.lineinfile:
    path: /etc/selinux/config
    regexp: '^SELINUX='
    line: SELINUX=enforcing

- name: Make sure group wheel is not in the sudoers configuration
  ansible.builtin.lineinfile:
    path: /etc/sudoers
    state: absent
    regexp: '^%wheel'

- name: Replace a localhost entry with our own
  ansible.builtin.lineinfile:
    path: /etc/hosts
    regexp: '^127\.0\.0\.1'
    line: 127.0.0.1 localhost
    owner: root
    group: root
    mode: '0644'

- name: Replace a localhost entry searching for a literal string to avoid escaping
  ansible.builtin.lineinfile:
    path: /etc/hosts
    search_string: '127.0.0.1'
    line: 127.0.0.1 localhost
    owner: root
    group: root
    mode: '0644'

- name: Ensure the default Apache port is 8080
  ansible.builtin.lineinfile:
    path: /etc/httpd/conf/httpd.conf
    regexp: '^Listen '
    insertafter: '^#Listen '
    line: Listen 8080

- name: Ensure php extension matches new pattern
  ansible.builtin.lineinfile:
    path: /etc/httpd/conf/httpd.conf
    search_string: '<FilesMatch ".php[45]?$">'
    insertafter: '^\t<Location \/>\n'
    line: '        <FilesMatch ".php[34]?$">'

- name: Ensure we have our own comment added to /etc/services
  ansible.builtin.lineinfile:
    path: /etc/services
    regexp: '^# port for http'
    insertbefore: '^www.*80/tcp'
    line: '# port for http by default'

- name: Add a line to a file if the file does not exist, without passing regexp
  ansible.builtin.lineinfile:
    path: /tmp/testfile
    line: 192.168.1.99 foo.lab.net foo
    create: yes

# NOTE: Yaml requires escaping backslashes in double quotes but not in single quotes
- name: Ensure the JBoss memory settings are exactly as needed
  ansible.builtin.lineinfile:
    path: /opt/jboss-as/bin/standalone.conf
    regexp: '^(.*)Xms(\d+)m(.*)$'
    line: '\1Xms${xms}m\3'
    backrefs: yes

# NOTE: Fully quoted because of the ': ' on the line. See the Gotchas in the YAML docs.
- name: Validate the sudoers file before saving
  ansible.builtin.lineinfile:
    path: /etc/sudoers
    state: present
    regexp: '^%ADMIN ALL='
    line: '%ADMIN ALL=(ALL) NOPASSWD: ALL'
    validate: /usr/sbin/visudo -cf %s

# See https://docs.python.org/3/library/re.html for further details on syntax
- name: Use backrefs with alternative group syntax to avoid conflicts with variable values
  ansible.builtin.lineinfile:
    path: /tmp/config
    regexp: ^(host=).*
    line: \g<1>{{ hostname }}
    backrefs: yes

