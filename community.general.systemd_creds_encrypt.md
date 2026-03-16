> MODULE [1mcommunity.general.systemd_creds_encrypt[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/systemd_creds_encrypt.py)

  This module encrypts input using `systemd''s `systemd-creds
  encrypt'.

[1mOPTIONS[0m (red indicates it is required):

   name    The credential name to embed in the encrypted credential
           data.
        default: null
        type: str

   not_after  The time when the credential shall not be used anymore.
              Takes a timestamp specification in the format described
              in `systemd.time(7)'.
        default: null
        type: str

   pretty  Pretty print the output so that it may be pasted directly
           into a unit file.
        default: false
        type: bool

   [1msecret[0m  The secret to encrypt.
        type: str

   timestamp  The timestamp to embed into the encrypted credential.
              Takes a timestamp specification in the format described
              in `systemd.time(7)'.
        default: null
        type: str

   user    A user name or numeric UID to encrypt the credential for.
           If set to the special string `self' it sets the user to the
           user of the calling process.
           Requires `systemd' 256 or later.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * `systemd-creds' requires `systemd' 250 or later.

[1mAUTHOR[0m: Thomas Sjögren (@konstruktoid)

[1mEXAMPLES:[0m
- name: Encrypt secret
  become: true
  community.general.systemd_creds_encrypt:
    name: db
    not_after: +48hr
    secret: access_token
  register: encrypted_secret

- name: Print the encrypted secret
  ansible.builtin.debug:
    msg: "{{ encrypted_secret }}"

[1mRETURN VALUES:[0m

   value   The Base64 encoded encrypted secret.
        returned: always
        sample: WhQZht+JQJax1aZemmGLxmAAAA...
        type: str

