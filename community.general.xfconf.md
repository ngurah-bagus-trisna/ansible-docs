> MODULE [1mcommunity.general.xfconf[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xfconf.py)

  This module allows for the manipulation of Xfce 4 Configuration with
  the help of `xfconf-query'.

[1mOPTIONS[0m (red indicates it is required):

   [1mchannel[0m  A Xfconf preference channel is a top-level tree key,
            inside of the Xfconf repository that corresponds to the
            location for which all application properties/keys are
            stored. See man xfconf-query(1).
        type: str

   force_array  Force array even if only one element.
        aliases: [array]
        default: false
        type: bool

   [1mproperty[0m  A Xfce preference key is an element in the Xfconf
             repository that corresponds to an application preference.
             See man xfconf-query(1).
        type: str

   state   The action to take upon the property/value.
           The state `get' has been removed in community.general
           5.0.0. Please use the module community.general.xfconf_info
           instead.
        choices: [present, absent]
        default: present
        type: str

   value   Preference properties typically have simple values such as
           strings, integers, or lists of strings and integers. See
           man xfconf-query(1).
        default: null
        elements: raw
        type: list

   value_type  The type of value being set.
               When providing more than one `value_type', the length
               of the list must be equal to the length of `value'.
               If only one `value_type' is provided, but `value'
               contains more than on element, that `value_type' is
               applied to all elements of `value'.
               If the `property' being set is an array and it can
               possibly have only one element in the array, then
               `force_array=true' must be used to ensure that
               `xfconf-query' interprets the value as an array rather
               than a scalar.
               Support for `uchar', `char', `uint64', and `int64' has
               been added in community.general 4.8.0.
        choices: [string, int, double, bool, uint, uchar, char, uint64, int64, float]
        default: null
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

[1mSEE ALSO:[0m
      * xfconf-query(1) man page
           Manual page of the `xfconf-query' tool at the XFCE
           documentation site.
           https://docs.xfce.org/xfce/xfconf/xfconf-query
      * xfconf - Configuration Storage System
           XFCE documentation for the Xfconf configuration
           system.
           https://docs.xfce.org/xfce/xfconf/start

[1mAUTHOR[0m: Joseph Benden (@jbenden), Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: Change the DPI to "192"
  xfconf:
    channel: "xsettings"
    property: "/Xft/DPI"
    value_type: "int"
    value: "192"

- name: Set workspace names (4)
  xfconf:
    channel: xfwm4
    property: /general/workspace_names
    value_type: string
    value: ['Main', 'Work1', 'Work2', 'Tmp']

- name: Set workspace names (1)
  xfconf:
    channel: xfwm4
    property: /general/workspace_names
    value_type: string
    value: ['Main']
    force_array: true

[1mRETURN VALUES:[0m

   channel  The channel specified in the module parameters.
        returned: success
        sample: xsettings
        type: str

   cmd     A list with the resulting `xfconf-query' command executed
           by the module.
        elements: str
        returned: success
        sample: [/usr/bin/xfconf-query, --channel, xfce4-panel, --property, /plugins/plugin-19/timezone,
          --create, --type, string, --set, Pacific/Auckland]
        type: list

   previous_value  The value of the preference key before executing
                   the module. Either a single string value or a list
                   of strings for array types.
                   This is a string or a list of strings.
        returned: success
        sample: '"96" or ["red", "blue", "green"]'
        type: any

   property  The property specified in the module parameters.
        returned: success
        sample: /Xft/DPI
        type: str

   value   The value of the preference key after executing the module.
           Either a single string value or a list of strings for array
           types.
           This is a string or a list of strings.
        returned: success
        sample: '''192'' or [''orange'', ''yellow'', ''violet'']'
        type: any

   value_type  The type of the value that was changed (`none' for
               `state=reset'). Either a single string value or a list
               of strings for array types.
               This is a string or a list of strings.
        returned: success
        sample: '"int" or ["str", "str", "str"]'
        type: any

   version  The version of the `xfconf-query' command.
        returned: success
        sample: 4.18.1
        type: str

