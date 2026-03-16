> MODULE [1mansible.builtin.tempfile[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/tempfile.py)

  The ansible.builtin.tempfile module creates temporary files and
  directories. `mktemp' command takes different parameters on various
  systems, this module helps to avoid troubles related to that.
  Files/directories created by module are accessible only by creator.
  In case you need to make them world-accessible you need to use
  ansible.builtin.file module.
  For Windows targets, use the ansible.windows.win_tempfile module
  instead.

[1mOPTIONS[0m (red indicates it is required):

   path    Location where temporary file or directory should be
           created.
           If path is not specified, the default system temporary
           directory will be used.
        default: null
        type: path

   prefix  Prefix of file/directory name created by module.
        default: ansible.
        type: str

   state   Whether to create file or directory.
        choices: [directory, file]
        default: file
        type: str

   suffix  Suffix of file/directory name created by module.
        default: ''
        type: str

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
        platforms: posix
        support: N/A

[1mSEE ALSO:[0m
      * Module ansible.builtin.file
           The official documentation on the
           ansible.builtin.file module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/file_module.html
      * Module ansible.windows.win_tempfile

[1mAUTHOR[0m: Krzysztof Magosa (@krzysztof-magosa)

[1mEXAMPLES:[0m
- name: Create temporary build directory
  ansible.builtin.tempfile:
    state: directory
    suffix: build

- name: Create temporary file
  ansible.builtin.tempfile:
    state: file
    suffix: temp
  register: tempfile_1

- name: Create a temporary file with a specific prefix
  ansible.builtin.tempfile:
     state: file
     suffix: txt
     prefix: myfile_

- name: Use the registered var and the file module to remove the temporary file
  ansible.builtin.file:
    path: "{{ tempfile_1.path }}"
    state: absent
  when: tempfile_1.path is defined

[1mRETURN VALUES:[0m

   path    Path to created file or directory.
        returned: success
        sample: /tmp/ansible.bMlvdk
        type: str

