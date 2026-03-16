> MODULE [1mcommunity.general.flatpak_remote[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/flatpak_remote.py)

  Allows users to add or remove flatpak remotes.
  The flatpak remotes concept is comparable to what is called
  repositories in other packaging formats.
  Currently, remote addition is only supported using `flatpakrepo'
  file URLs.
  Existing remotes will not be updated.
  See the community.general.flatpak module for managing flatpaks.

[1mOPTIONS[0m (red indicates it is required):

   enabled  Indicates whether this remote is enabled.
        default: true
        type: bool

   executable  The path to the `flatpak' executable to use.
               By default, this module looks for the `flatpak'
               executable on the path.
        default: flatpak
        type: str

   flatpakrepo_url  The URL to the `flatpakrepo' file representing the
                    repository remote to add.
                    When used with `state=present', the flatpak remote
                    specified under the `flatpakrepo_url' is added
                    using the specified installation `method'.
                    When used with `state=absent', this is not
                    required.
                    Required when `state=present'.
        default: null
        type: str

   method  The installation method to use.
           Defines if the `flatpak' is supposed to be installed
           globally for the whole `system' or only for the current
           `user'.
        choices: [system, user]
        default: system
        type: str

   [1mname[0m    The desired name for the flatpak remote to be registered
           under on the managed host.
           When used with `state=present', the remote will be added to
           the managed host under the specified `name'.
           When used with `state=absent' the remote with that name
           will be removed.
        type: str

   state   Indicates the desired package state.
        choices: [absent, present]
        default: present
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

[1mREQUIREMENTS:[0m  flatpak


[1mAUTHOR[0m: John Kwiatkoski (@JayKayy), Alexander Bethke (@oolongbrothers)

[1mEXAMPLES:[0m
- name: Add the Gnome flatpak remote to the system installation
  community.general.flatpak_remote:
    name: gnome
    state: present
    flatpakrepo_url: https://sdk.gnome.org/gnome-apps.flatpakrepo

- name: Add the flathub flatpak repository remote to the user installation
  community.general.flatpak_remote:
    name: flathub
    state: present
    flatpakrepo_url: https://dl.flathub.org/repo/flathub.flatpakrepo
    method: user

- name: Remove the Gnome flatpak remote from the user installation
  community.general.flatpak_remote:
    name: gnome
    state: absent
    method: user

- name: Remove the flathub remote from the system installation
  community.general.flatpak_remote:
    name: flathub
    state: absent

- name: Disable the flathub remote in the system installation
  community.general.flatpak_remote:
    name: flathub
    state: present
    enabled: false

[1mRETURN VALUES:[0m

   command  The exact flatpak command that was executed.
        returned: When a flatpak command has been executed
        sample: /usr/bin/flatpak remote-add --system flatpak-test https://dl.flathub.org/repo/flathub.flatpakrepo
        type: str

   msg     Module error message.
        returned: failure
        sample: Executable '/usr/local/bin/flatpak' was not found on the system.
        type: str

   rc      Return code from flatpak binary.
        returned: When a flatpak command has been executed
        sample: 0
        type: int

   stderr  Error output from flatpak binary.
        returned: When a flatpak command has been executed
        sample: 'error: GPG verification enabled, but no summary found (check that the configured
          URL in remote config is correct)
        
          '
        type: str

   stdout  Output from flatpak binary.
        returned: When a flatpak command has been executed
        sample: "flathub\tFlathub\thttps://dl.flathub.org/repo/\t1\t\n"
        type: str

