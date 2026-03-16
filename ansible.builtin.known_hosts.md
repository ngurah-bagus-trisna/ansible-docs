> MODULE [1mansible.builtin.known_hosts[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/known_hosts.py)

  The ansible.builtin.known_hosts module lets you add or remove host
  keys from the `known_hosts' file.
  Starting at Ansible 2.2, multiple entries per host are allowed, but
  only one for each key type supported by ssh. This is useful if
  you're going to want to use the ansible.builtin.git module over ssh,
  for example.
  If you have a very large number of host keys to manage, you will
  find the ansible.builtin.template module more useful.

[1mOPTIONS[0m (red indicates it is required):

   hash_host  Hash the hostname in the known_hosts file.
        default: 'no'
        type: bool

   key     The SSH public host key, as a string.
           Required if `state=present', optional when `state=absent',
           in which case all keys for the host are removed.
           The key must be in the right format for SSH (see sshd(8),
           section "SSH_KNOWN_HOSTS FILE FORMAT").
           Specifically, the key should not match the format that is
           found in an SSH pubkey file, but should rather have the
           hostname prepended to a line that includes the pubkey, the
           same way that it would appear in the known_hosts file. The
           value prepended to the line must also match the value of
           the name parameter.
           Should be of format `<hostname[,IP]> ssh-rsa <pubkey>'.
           For custom SSH port, `key' needs to specify port as well.
           See example section.
        default: null
        type: str

   [1mname[0m    The host to add or remove (must match a host specified in
           key). It will be converted to lowercase so that
           `ssh-keygen' can find it.
           Must match with <hostname> or <ip> present in key
           attribute.
           For custom SSH port, `name' needs to specify port as well.
           See example section.
        aliases: [host]
        type: str

   path    The known_hosts file to edit.
           The known_hosts file will be created if needed. The rest of
           the path must exist prior to running the module.
        default: ~/.ssh/known_hosts
        type: path

   state   `present' to add host keys.
           `absent' to remove host keys.
        choices: [absent, present]
        default: present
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

[1mAUTHOR[0m: Matthew Vernon (@mcv21)

[1mEXAMPLES:[0m
- name: Tell the host about our servers it might want to ssh to
  ansible.builtin.known_hosts:
    path: /etc/ssh/ssh_known_hosts
    name: foo.com.invalid
    key: "{{ lookup('ansible.builtin.file', 'pubkeys/foo.com.invalid') }}"

- name: Another way to call known_hosts
  ansible.builtin.known_hosts:
    name: host1.example.com   # or 10.9.8.77
    key: host1.example.com,10.9.8.77 ssh-rsa ASDeararAIUHI324324  # some key gibberish
    path: /etc/ssh/ssh_known_hosts
    state: present

- name: Add host with custom SSH port
  ansible.builtin.known_hosts:
    name: '[host1.example.com]:2222'
    key: '[host1.example.com]:2222 ssh-rsa ASDeararAIUHI324324' # some key gibberish
    path: /etc/ssh/ssh_known_hosts
    state: present

