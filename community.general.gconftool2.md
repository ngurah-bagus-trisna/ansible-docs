> MODULE [1mcommunity.general.gconftool2[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gconftool2.py)

  This module allows for the manipulation of GNOME 2 Configuration
  using `gconftool-2'. Please see the gconftool-2(1) man pages for
  more details.

[1mOPTIONS[0m (red indicates it is required):

   config_source  Specify a configuration source to use rather than
                  the default path.
        default: null
        type: str

   direct  Access the config database directly, bypassing server. If
           `direct' is specified then the `config_source' must be
           specified as well.
        default: false
        type: bool

   [1mkey[0m     A GConf preference key is an element in the GConf
           repository that corresponds to an application preference.
        type: str

   [1mstate[0m   The action to take upon the key/value.
        choices: [absent, present]
        type: str

   value   Preference keys typically have simple values such as
           strings, integers, or lists of strings and integers. This
           is ignored unless `state=present'.
        default: null
        type: str

   value_type  The type of value being set. This is ignored unless
               `state=present'.
        choices: [bool, float, int, string]
        default: null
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

[1mSEE ALSO:[0m
      * `gconftool-2' command manual page
           Manual page for the command.
           https://help.gnome.org/admin//system-admin-guide/2.32/gconf-6.html.en

[1mAUTHOR[0m: Kenneth D. Evensen (@kevensen)

[1mEXAMPLES:[0m
- name: Change the widget font to "Serif 12"
  community.general.gconftool2:
    key: "/desktop/gnome/interface/font_name"
    value_type: "string"
    value: "Serif 12"

[1mRETURN VALUES:[0m

   key     The key specified in the module parameters.
        returned: success
        sample: /desktop/gnome/interface/font_name
        type: str

   previous_value  The value of the preference key before executing
                   the module.
                   From community.general 7.0.0 onwards it returns
                   `null' for a non-existent `key', and returned `""'
                   before that.
        returned: success
        sample: Serif 12
        type: str

   value   The value of the preference key after executing the module
           or `null' if key is removed.
           From community.general 7.0.0 onwards it returns `null' for
           a non-existent `key', and returned `""' before that.
        returned: success
        sample: Serif 12
        type: str

   value_type  The type of the value that was changed.
        returned: success
        sample: string
        type: str

   version  Version of gconftool-2.
        returned: always
        sample: 3.2.6
        type: str

