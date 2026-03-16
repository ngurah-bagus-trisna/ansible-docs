> MODULE [1mcommunity.general.keyring_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/keyring_info.py)

  This module uses the keyring Python library
  <https://pypi.org/project/keyring/> to retrieve passphrases for a
  given service and username from the OS' native keyring.

[1mOPTIONS[0m (red indicates it is required):

   [1mkeyring_password[0m  Password to unlock keyring.
        type: str

   [1mservice[0m  The name of the service.
        type: str

   [1musername[0m  The user belonging to the service.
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

[1mREQUIREMENTS:[0m  keyring (Python library), gnome-keyring (application
        - required for headless Linux keyring access),
        dbus-run-session (application - required for
        headless Linux keyring access)


[1mAUTHOR[0m: Alexander Hussey (@ahussey-redhat)

[1mEXAMPLES:[0m
- name: Retrieve password for service_name/user_name
  community.general.keyring_info:
    service: test
    username: test1
    keyring_password: "{{ keyring_password }}"
  register: test_password

- name: Display password
  ansible.builtin.debug:
    msg: "{{ test_password.passphrase }}"

[1mRETURN VALUES:[0m

   passphrase  A string containing the password.
        returned: success and the password exists
        sample: Password123
        type: str

