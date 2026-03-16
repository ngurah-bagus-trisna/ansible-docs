> MODULE [1mcommunity.general.gio_mime[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gio_mime.py)

  This module allows configuring the default handler for a specific
  MIME type, to be used by applications built with the Gnome GIO API.

[1mOPTIONS[0m (red indicates it is required):

   [1mhandler[0m  Default handler will be set for the MIME type.
        type: str

   [1mmime_type[0m  MIME type for which a default handler will be set.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

[1mNOTES:[0m
      * This module is a thin wrapper around the `gio mime'
        command (and subcommand).
      * See man gio(1) for more details.

[1mSEE ALSO:[0m
      * `gio' command manual page
           Manual page for the command.
           https://man.archlinux.org/man/gio.1
      * GIO Documentation
           Reference documentation for the GIO API..
           https://docs.gtk.org/gio/

[1mAUTHOR[0m: Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: Set chrome as the default handler for https
  community.general.gio_mime:
    mime_type: x-scheme-handler/https
    handler: google-chrome.desktop
  register: result

[1mRETURN VALUES:[0m

   handler  The handler set as default.
        returned: success
        sample: google-chrome.desktop
        type: str

   stderr  The error output of the `gio' command.
        returned: failure
        sample: 'gio: Failed to load info for handler "never-existed.desktop"'
        type: str

   stdout  The output of the `gio' command.
        returned: success
        sample: Set google-chrome.desktop as the default for x-scheme-handler/https
        type: str

   version  Version of gio.
        returned: always
        sample: 2.80.0
        type: str

