> MODULE [1mcommunity.general.keyring[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keyring.py)

  This module uses the keyring Python library
  <https://pypi.org/project/keyring/> to set or delete passphrases for
  a given service and username from the OS' native keyring.

[1mOPTIONS[0m (red indicates it is required):

   [1mkeyring_password[0m  Password to unlock keyring.
        type: str

   [1mservice[0m  The name of the service.
        type: str

   state   Whether the password should exist.
        choices: [present, absent]
        default: present
        type: str

   user_password  The password to set.
        aliases: [password]
        default: null
        type: str

   [1musername[0m  The user belonging to the service.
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

[1mREQUIREMENTS:[0m  keyring (Python library), gnome-keyring (application
        - required for headless Gnome keyring access),
        dbus-run-session (application - required for
        headless Gnome keyring access)


[1mAUTHOR[0m: Alexander Hussey (@ahussey-redhat)

[1mEXAMPLES:[0m
- name: Set a password for test/test1
  community.general.keyring:
    service: test
    username: test1
    user_password: "{{ user_password }}"
    keyring_password: "{{ keyring_password }}"

- name: Delete the password for test/test1
  community.general.keyring:
    service: test
    username: test1
    user_password: "{{ user_password }}"
    keyring_password: "{{ keyring_password }}"
    state: absent

