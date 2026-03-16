> MODULE [1mansible.posix.patch[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/patch.py)

  Apply patch files using the GNU patch tool.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   backup  Passes `--backup --version-control=numbered' to patch,
           producing numbered backup copies.
        default: false
        type: bool

   basedir  Path of a base directory in which the patch file will be
            applied.
            May be omitted when `dest' option is specified, otherwise
            required.
        default: null
        type: path

   binary  Setting to `true' will disable patch's heuristic for
           transforming CRLF line endings into LF.
           Line endings of src and dest must match.
           If set to `false', `patch' will replace CRLF in `src' files
           on POSIX.
        default: false
        type: bool

   dest    Path of the file on the remote machine to be patched.
           The names of the files to be patched are usually taken from
           the patch file, but if there's just one file to be patched
           it can specified with this option.
        aliases: [originalfile]
        default: null
        type: path

   ignore_whitespace  Setting to `true' will ignore white space
                      changes between patch and input.
        default: false
        type: bool

   remote_src  If `false', it will search for src at
               originating/controller machine, if `true' it will go to
               the remote/target machine for the `src'.
        default: false
        type: bool

   [1msrc[0m     Path of the patch file as accepted by the GNU patch tool.
           If `remote_src' is `false', the patch source file is looked
           up from the module's [4mfiles[0m directory.
        aliases: [patchfile]
        type: path

   state   Whether the patch should be applied or reverted.
        choices: [absent, present]
        default: present
        type: str

   strip   Number that indicates the smallest prefix containing
           leading slashes that will be stripped from each file name
           found in the patch file.
           For more information see the strip parameter of the GNU
           patch tool.
        default: 0
        type: int

[1mNOTES:[0m
      * This module requires GNU [4mpatch[0m utility to be
        installed on the remote host.

[1mAUTHOR[0m: Jakub Jirutka (@jirutka), Luis Alberto Perez Lazaro (@luisperlaz)

[1mEXAMPLES:[0m
- name: Apply patch to one file
  ansible.posix.patch:
    src: /tmp/index.html.patch
    dest: /var/www/index.html

- name: Apply patch to multiple files under basedir
  ansible.posix.patch:
    src: /tmp/customize.patch
    basedir: /var/www
    strip: 1

- name: Revert patch to one file
  ansible.posix.patch:
    src: /tmp/index.html.patch
    dest: /var/www/index.html
    state: absent

