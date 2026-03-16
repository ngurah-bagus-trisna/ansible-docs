> MODULE [1mcommunity.general.flatpak[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/flatpak.py)

  Allows users to add or remove flatpaks.
  See the community.general.flatpak_remote module for managing flatpak
  remotes.

[1mOPTIONS[0m (red indicates it is required):

   executable  The path to the `flatpak' executable to use.
               By default, this module looks for the `flatpak'
               executable on the path.
        default: flatpak
        type: path

   method  The installation method to use.
           Defines if the `flatpak' is supposed to be installed
           globally for the whole `system' or only for the current
           `user'.
        choices: [system, user]
        default: system
        type: str

   [1mname[0m    The name of the flatpak to manage. To operate on several
           packages this can accept a list of packages.
           When used with `state=present', `name' can be specified as
           a URL to a `flatpakref' file or the unique reverse DNS name
           that identifies a flatpak.
           Both `https://' and `http://' URLs are supported.
           When supplying a reverse DNS name, you can use the `remote'
           option to specify on what remote to look for the flatpak.
           An example for a reverse DNS name is `org.gnome.gedit'.
           When used with `state=absent' or `state=latest', it is
           recommended to specify the name in the reverse DNS format.
           When supplying a URL with `state=absent' or `state=latest',
           the module will try to match the installed flatpak based on
           the name of the flatpakref to remove or update it. However,
           there is no guarantee that the names of the flatpakref file
           and the reverse DNS name of the installed flatpak do match.
        elements: str
        type: list

   no_dependencies  If installing runtime dependencies should be
                    omitted or not.
                    This parameter is primarily implemented for
                    integration testing this module. There might
                    however be some use cases where you would want to
                    have this, like when you are packaging your own
                    flatpaks.
        default: false
        type: bool

   remote  The flatpak remote (repository) to install the flatpak
           from.
           By default, `flathub' is assumed, but you do need to add
           the flathub flatpak_remote before you can use this.
           See the community.general.flatpak_remote module for
           managing flatpak remotes.
        default: flathub
        type: str

   state   Indicates the desired package state.
           The value `latest' is supported since community.general
           8.6.0.
        choices: [absent, present, latest]
        default: present
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - If `state=latest', the module will always return `changed=true'.
        support: partial

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  flatpak


[1mAUTHOR[0m: John Kwiatkoski (@JayKayy), Alexander Bethke (@oolongbrothers)

[1mEXAMPLES:[0m
- name: Install the spotify flatpak
  community.general.flatpak:
    name: https://s3.amazonaws.com/alexlarsson/spotify-repo/spotify.flatpakref
    state: present

- name: Install the gedit flatpak package without dependencies (not recommended)
  community.general.flatpak:
    name: https://git.gnome.org/browse/gnome-apps-nightly/plain/gedit.flatpakref
    state: present
    no_dependencies: true

- name: Install the gedit package from flathub for current user
  community.general.flatpak:
    name: org.gnome.gedit
    state: present
    method: user

- name: Install the Gnome Calendar flatpak from the gnome remote system-wide
  community.general.flatpak:
    name: org.gnome.Calendar
    state: present
    remote: gnome

- name: Install multiple packages
  community.general.flatpak:
    name:
      - org.gimp.GIMP
      - org.inkscape.Inkscape
      - org.mozilla.firefox

- name: Update the spotify flatpak
  community.general.flatpak:
    name: https://s3.amazonaws.com/alexlarsson/spotify-repo/spotify.flatpakref
    state: latest

- name: Update the gedit flatpak package without dependencies (not recommended)
  community.general.flatpak:
    name: https://git.gnome.org/browse/gnome-apps-nightly/plain/gedit.flatpakref
    state: latest
    no_dependencies: true

- name: Update the gedit package from flathub for current user
  community.general.flatpak:
    name: org.gnome.gedit
    state: latest
    method: user

- name: Update the Gnome Calendar flatpak from the gnome remote system-wide
  community.general.flatpak:
    name: org.gnome.Calendar
    state: latest
    remote: gnome

- name: Update multiple packages
  community.general.flatpak:
    name:
      - org.gimp.GIMP
      - org.inkscape.Inkscape
      - org.mozilla.firefox
    state: latest

- name: Remove the gedit flatpak
  community.general.flatpak:
    name: org.gnome.gedit
    state: absent

- name: Remove multiple packages
  community.general.flatpak:
    name:
      - org.gimp.GIMP
      - org.inkscape.Inkscape
      - org.mozilla.firefox
    state: absent

[1mRETURN VALUES:[0m

   command  The exact flatpak command that was executed.
        returned: When a flatpak command has been executed
        sample: /usr/bin/flatpak install --user --nontinteractive flathub org.gnome.Calculator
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
        sample: 'error: Error searching remote flathub: Can''t find ref org.gnome.KDE'
        type: str

   stdout  Output from flatpak binary.
        returned: When a flatpak command has been executed
        sample: "org.gnome.Calendar/x86_64/stable\tcurrent\norg.gnome.gitg/x86_64/stable\tcurrent\n"
        type: str

