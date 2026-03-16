> MODULE [1mcommunity.general.dconf[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dconf.py)

  This module allows modifications and reading of `dconf' database.
  The module is implemented as a wrapper around `dconf' tool. Please
  see the dconf(1) man page for more details.
  Since `dconf' requires a running D-Bus session to change values, the
  module will try to detect an existing session and reuse it, or run
  the tool using `dbus-run-session'.

[1mOPTIONS[0m (red indicates it is required):

   [1mkey[0m     A dconf key to modify or read from the dconf database.
        type: str

   state   The action to take upon the key/value.
        choices: [read, present, absent]
        default: present
        type: str

   value   Value to set for the specified dconf key. Value should be
           specified in GVariant format. Due to complexity of this
           format, it is best to have a look at existing values in the
           dconf database.
           Required for `state=present'.
           Although the type is specified as "raw", it should
           typically be specified as a string. However, boolean values
           in particular are handled properly even when specified as
           booleans rather than strings (in fact, handling booleans
           properly is why the type of this parameter is "raw").
        default: null
        type: raw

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
      * This module depends on `psutil' Python library (version
        4.0.0 and upwards), `dconf', `dbus-send', and
        `dbus-run-session' binaries. Depending on distribution
        you are using, you may need to install additional
        packages to have these available.
      * This module uses the `gi.repository' Python library when
        available for accurate comparison of values in `dconf'
        to values specified in Ansible code. `gi.repository' is
        likely to be present on most systems which have `dconf'
        but may not be present everywhere. When it is missing, a
        simple string comparison between values is used, and
        there may be false positives, that is, Ansible may think
        that a value is being changed when it is not. This
        fallback will be removed in a future version of this
        module, at which point the module will stop working on
        hosts without `gi.repository'.
      * Detection of existing, running D-Bus session, required
        to change settings using `dconf', is not 100% reliable
        due to implementation details of D-Bus daemon itself.
        This might lead to running applications not picking-up
        changes on-the-fly if options are changed using Ansible
        and `dbus-run-session'.
      * Keep in mind that the `dconf' CLI tool, which this
        module wraps around, utilises an unusual syntax for the
        values (GVariant). For example, if you wanted to provide
        a string value, the correct syntax would be
        `value="'myvalue'"' - with single quotes as part of the
        Ansible parameter value.
      * When using loops in combination with a value like
        `"[('xkb', 'us'), ('xkb', 'se')]"', you need to be aware
        of possible type conversions. Applying a filter `{{
        item.value | string }}' to the parameter variable can
        avoid potential conversion problems.
      * The easiest way to figure out exact syntax/value you
        need to provide for a key is by making the configuration
        change in application affected by the key, and then
        having a look at value set using commands `dconf dump
        /path/to/dir/' or `dconf read /path/to/key'.

[1mREQUIREMENTS:[0m  Optionally the `gi.repository' Python library
        (usually included in the OS on hosts which
        have `dconf'); this will become a non-optional
        requirement in a future major release of
        community.general.


[1mAUTHOR[0m: Branko Majic (@azaghal)

[1mEXAMPLES:[0m
- name: Configure available keyboard layouts in Gnome
  community.general.dconf:
    key: "/org/gnome/desktop/input-sources/sources"
    value: "[('xkb', 'us'), ('xkb', 'se')]"
    state: present

- name: Read currently available keyboard layouts in Gnome
  community.general.dconf:
    key: "/org/gnome/desktop/input-sources/sources"
    state: read
  register: keyboard_layouts

- name: Reset the available keyboard layouts in Gnome
  community.general.dconf:
    key: "/org/gnome/desktop/input-sources/sources"
    state: absent

- name: Configure available keyboard layouts in Cinnamon
  community.general.dconf:
    key: "/org/gnome/libgnomekbd/keyboard/layouts"
    value: "['us', 'se']"
    state: present

- name: Read currently available keyboard layouts in Cinnamon
  community.general.dconf:
    key: "/org/gnome/libgnomekbd/keyboard/layouts"
    state: read
  register: keyboard_layouts

- name: Reset the available keyboard layouts in Cinnamon
  community.general.dconf:
    key: "/org/gnome/libgnomekbd/keyboard/layouts"
    state: absent

- name: Disable desktop effects in Cinnamon
  community.general.dconf:
    key: "/org/cinnamon/desktop-effects"
    value: "false"
    state: present

[1mRETURN VALUES:[0m

   value   Value associated with the requested key.
        returned: success, state was "read"
        sample: '''Default'''
        type: str

