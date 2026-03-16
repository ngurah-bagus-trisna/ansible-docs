> MODULE [1mcommunity.general.systemd_creds_decrypt[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/systemd_creds_decrypt.py)

  This module decrypts input using `systemd''s `systemd-creds
  decrypt'.

[1mOPTIONS[0m (red indicates it is required):

   name    The credential name to validate the embedded credential
           name.
        default: null
        type: str

   newline  Whether to add a trailing newline character to the end of
            the output, if not present.
        default: false
        type: bool

   [1msecret[0m  The secret to decrypt.
        type: str

   timestamp  The timestamp to use to validate the `not-after'
              timestamp that was used during encryption.
              Takes a timestamp specification in the format described
              in `systemd.time(7)'.
        default: null
        type: str

   transcode  Whether to transcode the output before returning it.
        choices: [base64, unbase64, hex, unhex]
        default: null
        type: str

   user    A user name or numeric UID when decrypting from a specific
           user context.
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
- name: Decrypt secret
  community.general.systemd_creds_decrypt:
    name: db
    secret: "WhQZht+JQJax1aZemmGLxmAAAA..."
  register: decrypted_secret

- name: Print the decrypted secret
  ansible.builtin.debug:
    msg: "{{ decrypted_secret }}"

[1mRETURN VALUES:[0m

   value   The decrypted secret.
           Note that Ansible only supports returning UTF-8 encoded
           strings. If the decrypted secret is binary data, or a
           string encoded in another way, use `transcode=base64' or
           `transcode=hex' to circument this restriction. You then
           need to decode the data when using it, for example using
           the [ansible.builtin.b64decode] filter.
        returned: always
        sample: access_token
        type: str

