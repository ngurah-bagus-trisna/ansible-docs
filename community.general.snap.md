> MODULE [1mcommunity.general.snap[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/snap.py)

  Manages snaps packages.

[1mOPTIONS[0m (red indicates it is required):

   channel  Define which release of a snap is installed and tracked
            for updates. This option can only be specified if there is
            a single snap in the task.
            If not passed, the `snap' command will default to
            `stable'.
            If the value passed does not contain the `track', it will
            default to `latest'. For example, if `edge' is passed, the
            module will assume the channel to be `latest/edge'.
            See https://snapcraft.io/docs/channels for more details
            about snap channels.
        default: null
        type: str

   classic  Install a snap that has classic confinement.
            This option corresponds to the `--classic' argument of the
            `snap install' command.
            This level of confinement is permissive, granting full
            system access, similar to that of traditionally packaged
            applications that do not use sandboxing mechanisms. This
            option can only be specified when the task involves a
            single snap.
            See https://snapcraft.io/docs/snap-confinement for more
            details about classic confinement and confinement levels.
        default: false
        type: bool

   dangerous  Install the snap in dangerous mode, without validating
              its assertions and signatures.
              This is useful when installing local snaps that are
              either unsigned or have signatures that have not been
              acknowledged.
              See https://snapcraft.io/docs/install-modes for more
              details about installation modes.
        default: false
        type: bool

   [1mname[0m    Name of the snaps to be installed.
           Any named snap accepted by the `snap' command is valid.
           `dangerous=true' may be necessary when installing `.snap'
           files. See `dangerous' for more details.
        elements: str
        type: list

   options  Set options with pattern `key=value' or `snap:key=value'.
            If a snap name is given, the option will be applied to
            that snap only. If the snap name is omitted, the options
            will be applied to all snaps listed in `name'. Options
            will only be applied to active snaps.
            Options will only be applied when `state' is set to
            `present'. This is done after the necessary installation
            or refresh (upgrade/downgrade) of all the snaps listed in
            `name'.
            See https://snapcraft.io/docs/configuration-in-snaps for
            more details about snap configuration options.
        default: null
        elements: str
        type: list

   state   Desired state of the package.
           When `state=present' the module will use `snap install' if
           the snap is not installed, and `snap refresh' if it is
           installed but from a different channel.
        choices: [absent, present, enabled, disabled]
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

[1mNOTES:[0m
      * Privileged operations, such as installing and
        configuring snaps, require root priviledges. This is
        only the case if the user has not logged in to the Snap
        Store.

[1mSEE ALSO:[0m
      * Module community.general.snap_alias

[1mAUTHOR[0m: Victor Carceler (@vcarceler) <vcarceler@iespuigcastellar.xeill.net>, Stanislas Lange (@angristan) <angristan@pm.me>

[1mEXAMPLES:[0m
# Install "foo" and "bar" snap
- name: Install foo
  community.general.snap:
    name:
      - foo
      - bar

# Install "foo" snap with options par1=A and par2=B
- name: Install "foo" with options
  community.general.snap:
    name:
      - foo
    options:
      - par1=A
      - par2=B

# Install "foo" and "bar" snaps with common option com=A and specific options fooPar=X and barPar=Y
- name: Install "foo" and "bar" with options
  community.general.snap:
    name:
      - foo
      - bar
    options:
      - com=A
      - foo:fooPar=X
      - bar:barPar=Y

# Remove "foo" snap
- name: Remove foo
  community.general.snap:
    name: foo
    state: absent

# Install a snap with classic confinement
- name: Install "foo" with option --classic
  community.general.snap:
    name: foo
    classic: true

# Install a snap with from a specific channel
- name: Install "foo" with option --channel=latest/edge
  community.general.snap:
    name: foo
    channel: latest/edge

[1mRETURN VALUES:[0m

   channel  The channel the snaps were installed from.
        returned: When snaps are installed
        type: str

   classic  Whether or not the snaps were installed with the classic
            confinement.
        returned: When snaps are installed
        type: bool

   cmd     The command that was executed on the host.
        returned: When changed is true
        type: str

   options_changed  The list of options set/changed in format
                    `snap:key=value'.
        returned: When any options have been changed/set
        type: list

   snaps_installed  The list of actually installed snaps.
        returned: When any snaps have been installed
        type: list

   snaps_removed  The list of actually removed snaps.
        returned: When any snaps have been removed
        type: list

   version  Versions of snap components as reported by `snap version'.
        returned: always
        type: dict

