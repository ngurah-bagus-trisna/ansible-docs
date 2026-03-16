> MODULE [1mcommunity.general.github_key[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/github_key.py)

  Creates, removes, or updates GitHub access keys.

[1mOPTIONS[0m (red indicates it is required):

   force   The default is `true', which will replace the existing
           remote key if it is different than `pubkey'. If `false',
           the key will only be set if no key with the given `name'
           exists.
        default: true
        type: bool

   [1mname[0m    SSH key name.
        type: str

   pubkey  SSH public key value. Required when `state=present'.
        default: null
        type: str

   state   Whether to remove a key, ensure that it exists, or update
           its value.
        choices: [present, absent]
        default: present
        type: str

   [1mtoken[0m   GitHub Access Token with permission to list and create
           public keys.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Robert Estelle (@erydo)

[1mEXAMPLES:[0m
- name: Read SSH public key to authorize
  ansible.builtin.shell: cat /home/foo/.ssh/id_rsa.pub
  register: ssh_pub_key

- name: Authorize key with GitHub
  local_action:
    module: github_key
    name: Access Key for Some Machine
    token: '{{ github_access_token }}'
    pubkey: '{{ ssh_pub_key.stdout }}'

# Alternatively, a single task can be used reading a key from a file on the controller
- name: Authorize key with GitHub
  community.general.github_key:
    name: Access Key for Some Machine
    token: '{{ github_access_token }}'
    pubkey: "{{ lookup('ansible.builtin.file', '/home/foo/.ssh/id_rsa.pub') }}"

[1mRETURN VALUES:[0m

   deleted_keys  An array of key objects that were deleted. Only
                 present on state=absent.
        returned: When state=absent
        sample: [{created_at: 'YYYY-MM-DDTHH:MM:SZ', id: 0, key: BASE64 encoded key, read_only: false,
            url: 'http://example.com/github key'}]
        type: list

   key     Metadata about the key just created. Only present on
           state=present.
        returned: success
        sample:
          created_at: YYYY-MM-DDTHH:MM:SZ
          id: 0
          key: BASE64 encoded key
          read_only: false
          url: http://example.com/github key
        type: dict

   matching_keys  An array of keys matching the specified name. Only
                  present on state=present.
        returned: When state=present
        sample: [{created_at: 'YYYY-MM-DDTHH:MM:SZ', id: 0, key: BASE64 encoded key, read_only: false,
            url: 'http://example.com/github key'}]
        type: list

