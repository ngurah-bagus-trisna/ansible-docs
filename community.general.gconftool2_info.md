> MODULE [1mcommunity.general.gconftool2_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gconftool2_info.py)

  This module allows retrieving application preferences from the GConf
  database, with the help of `gconftool-2'.

[1mOPTIONS[0m (red indicates it is required):

   [1mkey[0m     The key name for an element in the GConf database.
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

[1mSEE ALSO:[0m
      * `gconftool-2' command manual page
           Manual page for the command.
           https://help.gnome.org/admin//system-admin-guide/2.32/gconf-6.html.en
      * gconf repository (archived)
           Git repository for the project. It is an archived
           project, so the repository is read-only.
           https://gitlab.gnome.org/Archive/gconf

[1mAUTHOR[0m: Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: Get value for a certain key in the database.
  community.general.gconftool2_info:
    key: /desktop/gnome/background/picture_filename
  register: result

[1mRETURN VALUES:[0m

   value   The value of the property.
        returned: success
        sample: Monospace 10
        type: str

   version  Version of gconftool-2.
        returned: always
        sample: 3.2.6
        type: str

