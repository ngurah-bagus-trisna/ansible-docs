> MODULE [1mcommunity.general.osx_defaults[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/osx_defaults.py)

  This module allows users to read, write, and delete macOS user
  defaults from Ansible scripts.
  MacOS applications and other programs use the defaults system to
  record user preferences and other information that must be
  maintained when the applications are not running (such as default
  font for new documents, or the position of an Info panel).

[1mOPTIONS[0m (red indicates it is required):

   array_add  Add new elements to the array for a key which has an
              array as its value.
        default: false
        type: bool

   check_type  Checks if the type of the provided `value' matches the
               type of an existing default.
               If the types do not match, raises an error.
        default: true
        type: bool

   domain  The domain is a domain name of the form
           `com.companyname.appname'.
        default: NSGlobalDomain
        type: str

   host    The host on which the preference should apply.
           The special value `currentHost' corresponds to the
           `-currentHost' switch of the defaults commandline tool.
        default: null
        type: str

   key     The key of the user preference.
        default: null
        type: str

   path    The path in which to search for `defaults'.
        default: /usr/bin:/usr/local/bin
        type: str

   state   The state of the user defaults.
           If set to `list' will query the given parameter specified
           by `key'. Returns `null' is nothing found or mis-spelled.
        choices: [absent, list, present]
        default: present
        type: str

   type    The type of value to write.
        choices: [array, bool, boolean, date, float, int, integer, string]
        default: string
        type: str

   value   The value to write.
           Only required when `state=present'.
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
      * Apple Mac caches defaults. You may need to logout and
        login to apply the changes.

[1mAUTHOR[0m: Franck Nijhof (!UNKNOWN)

[1mEXAMPLES:[0m
- name: Set boolean valued key for application domain
  community.general.osx_defaults:
    domain: com.apple.Safari
    key: IncludeInternalDebugMenu
    type: bool
    value: true
    state: present

- name: Set string valued key for global domain
  community.general.osx_defaults:
    domain: NSGlobalDomain
    key: AppleMeasurementUnits
    type: string
    value: Centimeters
    state: present

- name: Set int valued key for arbitrary plist
  community.general.osx_defaults:
    domain: /Library/Preferences/com.apple.SoftwareUpdate
    key: AutomaticCheckEnabled
    type: int
    value: 1
  become: true

- name: Set int valued key only for the current host
  community.general.osx_defaults:
    domain: com.apple.screensaver
    host: currentHost
    key: showClock
    type: int
    value: 1

- name: Defaults to global domain and setting value
  community.general.osx_defaults:
    key: AppleMeasurementUnits
    type: string
    value: Centimeters

- name: Setting an array valued key
  community.general.osx_defaults:
    key: AppleLanguages
    type: array
    value:
      - en
      - nl

- name: Removing a key
  community.general.osx_defaults:
    domain: com.geekchimp.macable
    key: ExampleKeyToRemove
    state: absent

