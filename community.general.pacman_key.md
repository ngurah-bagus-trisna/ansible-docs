> MODULE [1mcommunity.general.pacman_key[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pacman_key.py)

  Add or remove gpg keys from the pacman keyring.

[1mOPTIONS[0m (red indicates it is required):

   data    The keyfile contents to add to the keyring.
           Must be of `PGP PUBLIC KEY BLOCK' type.
        default: null
        type: str

   file    The path to a keyfile on the remote server to add to the
           keyring.
           Remote file must be of `PGP PUBLIC KEY BLOCK' type.
        default: null
        type: path

   force_update  This forces the key to be updated if it already
                 exists in the keyring.
        default: false
        type: bool

   [1mid[0m      The 40 character identifier of the key.
           Including this allows check mode to correctly report the
           changed state.
           Do not specify a subkey ID, instead specify the primary key
           ID.
        type: str

   keyring  The full path to the keyring folder on the remote server.
            If not specified, module will use pacman's default
            (`/etc/pacman.d/gnupg').
            Useful if the remote system requires an alternative gnupg
            directory.
        default: /etc/pacman.d/gnupg
        type: path

   keyserver  The keyserver used to retrieve key from.
        default: null
        type: str

   state   Ensures that the key is present (added) or absent
           (revoked).
        choices: [absent, present]
        default: present
        type: str

   url     The URL to retrieve keyfile from.
           Remote file must be of `PGP PUBLIC KEY BLOCK' type.
        default: null
        type: str

   verify  Whether or not to verify the keyfile's key ID against
           specified key ID.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Use full-length key ID (40 characters).
      * Keys will be verified when using `data', `file', or
        `url' unless `verify' is overridden.
      * Keys will be locally signed after being imported into
        the keyring.
      * If the key ID exists in the keyring, the key will not be
        added unless `force_update' is specified.
      * `data', `file', `url', and `keyserver' are mutually
        exclusive.

[1mREQUIREMENTS:[0m  gpg, pacman-key


[1mAUTHOR[0m: George Rawlinson (@grawlinson)

[1mEXAMPLES:[0m
- name: Import a key via local file
  community.general.pacman_key:
    id: 01234567890ABCDE01234567890ABCDE12345678
    data: "{{ lookup('file', 'keyfile.asc') }}"
    state: present

- name: Import a key via remote file
  community.general.pacman_key:
    id: 01234567890ABCDE01234567890ABCDE12345678
    file: /tmp/keyfile.asc
    state: present

- name: Import a key via url
  community.general.pacman_key:
    id: 01234567890ABCDE01234567890ABCDE12345678
    url: https://domain.tld/keys/keyfile.asc
    state: present

- name: Import a key via keyserver
  community.general.pacman_key:
    id: 01234567890ABCDE01234567890ABCDE12345678
    keyserver: keyserver.domain.tld

- name: Import a key into an alternative keyring
  community.general.pacman_key:
    id: 01234567890ABCDE01234567890ABCDE12345678
    file: /tmp/keyfile.asc
    keyring: /etc/pacman.d/gnupg-alternative

- name: Remove a key from the keyring
  community.general.pacman_key:
    id: 01234567890ABCDE01234567890ABCDE12345678
    state: absent

