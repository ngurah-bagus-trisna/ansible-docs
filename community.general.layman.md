> MODULE [1mcommunity.general.layman[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/layman.py)

  Uses Layman to manage an additional repositories for the Portage
  package manager on Gentoo Linux. Please note that Layman must be
  installed on a managed node prior using this module.

[1mOPTIONS[0m (red indicates it is required):

   list_url  An URL of the alternative overlays list that defines the
             overlay to install. This list will be fetched and saved
             under `${overlay_defs}/${name}.xml', where `overlay_defs'
             is read from the Layman's configuration.
        aliases: [url]
        default: null
        type: str

   [1mname[0m    The overlay ID to install, synchronize, or uninstall. Use
           `ALL' to sync all of the installed overlays (can be used
           only when `state=updated').
        type: str

   state   Whether to install (`present'), sync (`updated'), or
           uninstall (`absent') the overlay.
        choices: [present, absent, updated]
        default: present
        type: str

   validate_certs  If `false', SSL certificates will not be validated.
                   This should only be set to `false' when no other
                   option exists.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  layman python module


[1mAUTHOR[0m: Jakub Jirutka (@jirutka)

[1mEXAMPLES:[0m
- name: Install the overlay mozilla which is on the central overlays list
  community.general.layman:
    name: mozilla

- name: Install the overlay cvut from the specified alternative list
  community.general.layman:
    name: cvut
    list_url: 'http://raw.github.com/cvut/gentoo-overlay/master/overlay.xml'

- name: Update (sync) the overlay cvut or install if not installed yet
  community.general.layman:
    name: cvut
    list_url: 'http://raw.github.com/cvut/gentoo-overlay/master/overlay.xml'
    state: updated

- name: Update (sync) all of the installed overlays
  community.general.layman:
    name: ALL
    state: updated

- name: Uninstall the overlay cvut
  community.general.layman:
    name: cvut
    state: absent

