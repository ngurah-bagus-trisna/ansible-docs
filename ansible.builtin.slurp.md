> MODULE [1mansible.builtin.slurp[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/slurp.py)

  This module works like ansible.builtin.fetch. It is used for
  fetching a base64- encoded blob containing the data in a remote
  file.
  This module is also supported for Windows targets.

[1mOPTIONS[0m (red indicates it is required):

   [1msrc[0m     The file on the remote system to fetch. This [4mmust[0m
           be a file, not a directory.
        aliases: [path]
        type: path

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix, windows
        support: N/A

[1mNOTES:[0m
      * This module returns an 'in memory' base64 encoded
        version of the file, take into account that this will
        require at least twice the RAM as the original file
        size.

[1mSEE ALSO:[0m
      * Module ansible.builtin.fetch
           The official documentation on the
           ansible.builtin.fetch module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/fetch_module.html

[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan (@mpdehaan)

[1mEXAMPLES:[0m
- name: Find out what the remote machine's mounts are
  ansible.builtin.slurp:
    src: /proc/mounts
  register: mounts

- name: Print returned information
  ansible.builtin.debug:
    msg: "{{ mounts['content'] | b64decode }}"

# From the commandline, find the pid of the remote machine's sshd
# $ ansible host -m ansible.builtin.slurp -a 'src=/var/run/sshd.pid'
# host | SUCCESS => {
#     "changed": false,
#     "content": "MjE3OQo=",
#     "encoding": "base64",
#     "source": "/var/run/sshd.pid"
# }
# $ echo MjE3OQo= | base64 -d
# 2179

[1mRETURN VALUES:[0m

   content  Encoded file content
        returned: success
        sample: MjE3OQo=
        type: str

   encoding  Type of encoding used for file
        returned: success
        sample: base64
        type: str

   source  Actual path of file slurped
        returned: success
        sample: /var/run/sshd.pid
        type: str

