> MODULE [1mansible.builtin.rpm_key[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/rpm_key.py)

  Adds or removes `rpm --import' a gpg key to your rpm database.

[1mOPTIONS[0m (red indicates it is required):

   fingerprint  The long-form fingerprint of the key being imported.
                This will be used to verify the specified key.
        default: null
        elements: str
        type: list

   [1mkey[0m     Key that will be modified. Can be a url, a file on the
           managed node, or a keyid if the key already exists in the
           database.
        type: str

   state   If the key will be imported or removed from the rpm db.
        choices: [absent, present]
        default: present
        type: str

   validate_certs  If `false' and the `key' is a url starting with
                   `https', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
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
        platforms: rhel
        support: N/A

[1mAUTHOR[0m: Hector Acosta (@hacosta) <hector.acosta@gazzang.com>

[1mEXAMPLES:[0m
- name: Import a key from a url
  ansible.builtin.rpm_key:
    state: present
    key: http://apt.sw.be/RPM-GPG-KEY.dag.txt

- name: Import a key from a file
  ansible.builtin.rpm_key:
    state: present
    key: /path/to/key.gpg

- name: Ensure a key is not present in the db
  ansible.builtin.rpm_key:
    state: absent
    key: DEADB33F

- name: Verify the key, using a fingerprint, before import
  ansible.builtin.rpm_key:
    key: /path/to/RPM-GPG-KEY.dag.txt
    fingerprint: EBC6 E12C 62B1 C734 026B  2122 A20E 5214 6B8D 79E6

- name: Verify the key, using multiple fingerprints, before import
  ansible.builtin.rpm_key:
    key: /path/to/RPM-GPG-KEY.dag.txt
    fingerprint:
      - EBC6 E12C 62B1 C734 026B  2122 A20E 5214 6B8D 79E6
      - 19B7 913E 6284 8E3F 4D78 D6B4 ECD9 1AB2 2EB6 8D86

