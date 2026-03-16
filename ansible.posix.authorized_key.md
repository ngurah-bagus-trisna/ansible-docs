> MODULE [1mansible.posix.authorized_key[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/authorized_key.py)

  Adds or removes SSH authorized keys for particular user accounts.

[1mOPTIONS[0m (red indicates it is required):

   comment  Change the comment on the public key.
            Rewriting the comment is useful in cases such as fetching
            it from GitHub or GitLab.
            If no comment is specified, the existing comment will be
            kept.
        default: null
        type: str

   exclusive  Whether to remove all other non-specified keys from the
              authorized_keys file.
              Multiple keys can be specified in a single `key' string
              value by separating them by newlines.
              This option is not loop aware, so if you use `with_' ,
              it will be exclusive per iteration of the loop.
              If you want multiple keys in the file you need to pass
              them all to `key' in a single batch as mentioned above.
        default: false
        type: bool

   follow  Follow path symlink instead of replacing it.
        default: false
        type: bool

   [1mkey[0m     The SSH public key(s), as a string or (since Ansible 1.9)
           url (https://github.com/username.keys).
        type: str

   key_options  A string of ssh key options to be prepended to the key
                in the authorized_keys file.
        default: null
        type: str

   manage_dir  Whether this module should manage the directory of the
               authorized key file.
               If set to `true', the module will create the directory,
               as well as set the owner and permissions of an existing
               directory.
               Be sure to set `manage_dir=false' if you are using an
               alternate directory for authorized_keys, as set with
               `path', since you could lock yourself out of SSH
               access.
               See the example below.
        default: true
        type: bool

   path    Alternate path to the authorized_keys file.
           When unset, this value defaults to
           [4m~/.ssh/authorized_keys[0m.
        default: null
        type: path

   state   Whether the given key (with the given key_options) should
           or should not be in the file.
        choices: [absent, present]
        default: present
        type: str

   [1muser[0m    The username on the remote host whose authorized_keys file
           will be modified.
        type: str

   validate_certs  This only applies if using a https url as the
                   source of the keys.
                   If set to `false', the SSL certificates will not be
                   validated.
                   This should only set to `false' used on personally
                   controlled sites using self-signed certificates as
                   it avoids verifying the source site.
                   Prior to 2.1 the code worked as if this was set to
                   `true'.
        default: true
        type: bool

[1mAUTHOR[0m: Ansible Core Team

[1mEXAMPLES:[0m
- name: Set authorized key taken from file
  ansible.posix.authorized_key:
    user: charlie
    state: present
    key: "{{ lookup('file', '/home/charlie/.ssh/id_rsa.pub') }}"

- name: Set authorized keys taken from url
  ansible.posix.authorized_key:
    user: charlie
    state: present
    key: https://github.com/charlie.keys

- name: Set authorized keys taken from url using lookup
  ansible.posix.authorized_key:
    user: charlie
    state: present
    key: "{{ lookup('url', 'https://github.com/charlie.keys', split_lines=False) }}"

- name: Set authorized key in alternate location
  ansible.posix.authorized_key:
    user: charlie
    state: present
    key: "{{ lookup('file', '/home/charlie/.ssh/id_rsa.pub') }}"
    path: /etc/ssh/authorized_keys/charlie
    manage_dir: false

- name: Set up multiple authorized keys
  ansible.posix.authorized_key:
    user: deploy
    state: present
    key: '{{ item }}'
  with_file:
    - public_keys/doe-jane
    - public_keys/doe-john

- name: Set authorized key defining key options
  ansible.posix.authorized_key:
    user: charlie
    state: present
    key: "{{ lookup('file', '/home/charlie/.ssh/id_rsa.pub') }}"
    key_options: 'no-port-forwarding,from="10.0.1.1"'

- name: Set authorized key without validating the TLS/SSL certificates
  ansible.posix.authorized_key:
    user: charlie
    state: present
    key: https://github.com/user.keys
    validate_certs: false

- name: Set authorized key, removing all the authorized keys already set
  ansible.posix.authorized_key:
    user: root
    key: "{{ lookup('file', 'public_keys/doe-jane') }}"
    state: present
    exclusive: true

- name: Set authorized key for user ubuntu copying it from current user
  ansible.posix.authorized_key:
    user: ubuntu
    state: present
    key: "{{ lookup('file', lookup('env','HOME') + '/.ssh/id_rsa.pub') }}"

[1mRETURN VALUES:[0m

   exclusive  If the key has been forced to be exclusive or not.
        returned: success
        sample: false
        type: bool

   key     The key that the module was running against.
        returned: success
        sample: https://github.com/user.keys
        type: str

   key_option  Key options related to the key.
        returned: success
        sample: null
        type: str

   keyfile  Path for authorized key file.
        returned: success
        sample: /home/user/.ssh/authorized_keys
        type: str

   manage_dir  Whether this module managed the directory of the
               authorized key file.
        returned: success
        sample: true
        type: bool

   path    Alternate path to the authorized_keys file
        returned: success
        sample: null
        type: str

   state   Whether the given key (with the given key_options) should
           or should not be in the file
        returned: success
        sample: present
        type: str

   unique  Whether the key is unique
        returned: success
        sample: false
        type: bool

   user    The username on the remote host whose authorized_keys file
           will be modified
        returned: success
        sample: user
        type: str

   validate_certs  This only applies if using a https url as the
                   source of the keys. If set to `false', the SSL
                   certificates will not be validated.
        returned: success
        sample: true
        type: bool

