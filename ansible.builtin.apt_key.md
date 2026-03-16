> MODULE [1mansible.builtin.apt_key[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/apt_key.py)

  Add or remove an [4mapt[0m key, optionally downloading it.

[1mOPTIONS[0m (red indicates it is required):

   data    The keyfile contents to add to the keyring.
        default: null
        type: str

   file    The path to a keyfile on the remote server to add to the
           keyring.
        default: null
        type: path

   id      The identifier of the key.
           Including this allows check mode to correctly report the
           changed state.
           If specifying a subkey's id be aware that apt-key does not
           understand how to remove keys via a subkey id. Specify the
           primary key's id instead.
           This parameter is required when `state' is set to `absent'.
        default: null
        type: str

   keyring  The full path to specific keyring file in
            `/etc/apt/trusted.gpg.d/'.
        default: null
        type: path

   keyserver  The keyserver to retrieve key from.
        default: null
        type: str

   state   Ensures that the key is present (added) or absent
           (revoked).
        choices: [absent, present]
        default: present
        type: str

   url     The URL to retrieve key from.
        default: null
        type: str

   validate_certs  If `false', SSL certificates for the target url
                   will not be validated. This should only be used on
                   personally controlled sites using self-signed
                   certificates.
        default: 'yes'
        type: bool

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
        platforms: debian
        support: N/A

[1mNOTES:[0m
      * The `apt-key' command used by this module has been
        deprecated. See the Debian wiki
        <https://wiki.debian.org/DebianRepository/UseThirdParty>
        for details. This module is kept for backwards
        compatibility for systems that still use `apt-key' as
        the main way to manage apt repository keys.
      * As a sanity check, downloaded key id must match the one
        specified.
      * Use full fingerprint (40 characters) key ids to avoid
        key collisions. To generate a full-fingerprint imported
        key: `apt-key adv --list-public-keys --with-fingerprint
        --with-colons'.
      * If you specify both the key `id' and the `url' with
        `state=present', the task can verify or add the key as
        needed.
      * Adding a new key requires an apt cache update (e.g.
        using the ansible.builtin.apt module's `update_cache'
        option).
      * The `apt-key' utility has been deprecated and removed in
        modern debian versions, use
        ansible.builtin.deb822_repository as an alternative to
        ansible.builtin.apt_repository + apt_key combinations.

[1mSEE ALSO:[0m
      * Module ansible.builtin.deb822_repository
           The official documentation on the
           ansible.builtin.deb822_repository module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/deb822_repository_module.html

[1mREQUIREMENTS:[0m  gpg


[1mAUTHOR[0m: Jayson Vantuyl (@jvantuyl)

[1mEXAMPLES:[0m
- name: One way to avoid apt_key once it is removed from your distro, armored keys should use .asc extension, binary should use .gpg
  block:
    - name: somerepo | no apt key
      ansible.builtin.get_url:
        url: https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x36a1d7869245c8950f966e92d8576a8ba88d21e9
        dest: /etc/apt/keyrings/myrepo.asc
        checksum: sha256:bb42f0db45d46bab5f9ec619e1a47360b94c27142e57aa71f7050d08672309e0

    - name: somerepo | apt source
      ansible.builtin.apt_repository:
        repo: "deb [arch=amd64 signed-by=/etc/apt/keyrings/myrepo.asc] https://download.example.com/linux/ubuntu {{ ansible_distribution_release }} stable"
        state: present

- name: Add an apt key by id from a keyserver
  ansible.builtin.apt_key:
    keyserver: keyserver.ubuntu.com
    id: 36A1D7869245C8950F966E92D8576A8BA88D21E9

- name: Add an Apt signing key, uses whichever key is at the URL
  ansible.builtin.apt_key:
    url: https://ftp-master.debian.org/keys/archive-key-6.0.asc
    state: present

- name: Add an Apt signing key, will not download if present
  ansible.builtin.apt_key:
    id: 9FED2BCBDCD29CDF762678CBAED4B06F473041FA
    url: https://ftp-master.debian.org/keys/archive-key-6.0.asc
    state: presenthttps://download.docker.com/linux/ubuntu/gpg

- name: Remove a Apt specific signing key, leading 0x is valid
  ansible.builtin.apt_key:
    id: 0x9FED2BCBDCD29CDF762678CBAED4B06F473041FA
    state: absent

# Use armored file since utf-8 string is expected. Must be of "PGP PUBLIC KEY BLOCK" type.
- name: Add a key from a file on the Ansible server
  ansible.builtin.apt_key:
    data: "{{ lookup('ansible.builtin.file', 'apt.asc') }}"
    state: present

- name: Add an Apt signing key to a specific keyring file
  ansible.builtin.apt_key:
    id: 9FED2BCBDCD29CDF762678CBAED4B06F473041FA
    url: https://ftp-master.debian.org/keys/archive-key-6.0.asc
    keyring: /etc/apt/trusted.gpg.d/debian.gpg

- name: Add Apt signing key on remote server to keyring
  ansible.builtin.apt_key:
    id: 9FED2BCBDCD29CDF762678CBAED4B06F473041FA
    file: /tmp/apt.gpg
    state: present

[1mRETURN VALUES:[0m

   after   List of apt key ids or fingerprints after any modification
        returned: on change
        sample: [D8576A8BA88D21E9, 3B4FE6ACC0B21F32, D94AA3F0EFE21092, 871920D1991BC93C]
        type: list

   before  List of apt key ids or fingprints before any modifications
        returned: always
        sample: [3B4FE6ACC0B21F32, D94AA3F0EFE21092, 871920D1991BC93C]
        type: list

   fp      Fingerprint of the key to import
        returned: always
        sample: D8576A8BA88D21E9
        type: str

   id      key id from source
        returned: always
        sample: 36A1D7869245C8950F966E92D8576A8BA88D21E9
        type: str

   key_id  calculated key id, it should be same as 'id', but can be
           different
        returned: always
        sample: 36A1D7869245C8950F966E92D8576A8BA88D21E9
        type: str

   short_id  calculated short key id
        returned: always
        sample: A88D21E9
        type: str

