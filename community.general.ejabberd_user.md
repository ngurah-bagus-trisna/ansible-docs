> MODULE [1mcommunity.general.ejabberd_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ejabberd_user.py)

  This module provides user management for ejabberd servers.

[1mOPTIONS[0m (red indicates it is required):

   [1mhost[0m    The ejabberd host associated with this username.
        type: str

   password  The password to assign to the username.
        default: null
        type: str

   state   Describe the desired state of the user to be managed.
        choices: [present, absent]
        default: present
        type: str

   [1musername[0m  The name of the user to manage.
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

[1mNOTES:[0m
      * Password parameter is required for `state=present' only.
      * Passwords must be stored in clear text for this release.
      * The ejabberd configuration file must include
        mod_admin_extra as a module.

[1mREQUIREMENTS:[0m  ejabberd with mod_admin_extra


[1mAUTHOR[0m: Peter Sprygada (@privateip)

[1mEXAMPLES:[0m
# Example playbook entries using the ejabberd_user module to manage users state.

- name: Create a user if it does not exist
  community.general.ejabberd_user:
    username: test
    host: server
    password: password

- name: Delete a user if it exists
  community.general.ejabberd_user:
    username: test
    host: server
    state: absent

