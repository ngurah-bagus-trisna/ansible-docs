> MODULE [1mcommunity.general.xfconf_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xfconf_info.py)

  This module allows retrieving Xfce 4 configurations with the help of
  `xfconf-query'.

[1mOPTIONS[0m (red indicates it is required):

   channel  A Xfconf preference channel is a top-level tree key,
            inside of the Xfconf repository that corresponds to the
            location for which all application properties/keys are
            stored.
            If not provided, the module lists all available channels.
        default: null
        type: str

   property  A Xfce preference key is an element in the Xfconf
             repository that corresponds to an application preference.
             If provided, then `channel' is required.
             If not provided and a `channel' is provided, then the
             module lists all available properties in that `channel'.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full
        version_added: 3.3.0
        version_added_collection: community.general

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * See man xfconf-query(1) for more details.

[1mAUTHOR[0m: Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: Get list of all available channels
  community.general.xfconf_info: {}
  register: result

- name: Get list of all properties in a specific channel
  community.general.xfconf_info:
    channel: xsettings
  register: result

- name: Retrieve the DPI value
  community.general.xfconf_info:
    channel: xsettings
    property: /Xft/DPI
  register: result

- name: Get workspace names (4)
  community.general.xfconf_info:
    channel: xfwm4
    property: /general/workspace_names
  register: result

[1mRETURN VALUES:[0m

   channels  List of available channels.
             Returned when the module receives no parameter at all.
        elements: str
        returned: success
        sample: [xfce4-desktop, displays, xsettings, xfwm4]
        type: list

   is_array  Flag indicating whether the property is an array or not.
        returned: success
        type: bool

   properties  List of available properties for a specific channel.
               Returned by passing only the `channel' parameter to the
               module.
        elements: str
        returned: success
        sample: [/Gdk/WindowScalingFactor, /Gtk/ButtonImages, /Gtk/CursorThemeSize, /Gtk/DecorationLayout,
          /Gtk/FontName, /Gtk/MenuImages, /Gtk/MonospaceFontName, /Net/DoubleClickTime, /Net/IconThemeName,
          /Net/ThemeName, /Xft/Antialias, /Xft/Hinting, /Xft/HintStyle, /Xft/RGBA]
        type: list

   value   The value of the property. Empty if the property is of
           array type.
        returned: success
        sample: Monospace 10
        type: str

   value_array  The array value of the property. Empty if the property
                is not of array type.
        elements: str
        returned: success
        sample: [Main, Work, Tmp]
        type: list

   version  The version of the `xfconf-query' command.
        returned: success
        sample: 4.18.1
        type: str

