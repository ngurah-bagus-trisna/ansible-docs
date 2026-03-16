> MODULE [1mcommunity.general.solaris_zone[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/solaris_zone.py)

  Create, start, stop and delete Solaris zones.
  This module does not currently allow changing of options for a zone
  that is already been created.

[1mOPTIONS[0m (red indicates it is required):

   attach_options  Extra options to the zoneadm attach command. For
                   example, this can be used to specify whether a
                   minimum or full update of packages is required and
                   if any packages need to be deleted. For valid
                   values, see zoneadm(1M).
        default: ''
        type: str

   config  The `zonecfg' configuration commands for this zone. See
           zonecfg(1M) for the valid options and syntax. Typically
           this is a list of options separated by semi-colons or new
           lines, for example `set auto-boot=true;add net;set
           physical=bge0;set address=10.1.1.1;end'.
        default: ''
        type: str

   create_options  Extra options to the zonecfg(1M) create command.
        default: ''
        type: str

   install_options  Extra options to the zoneadm(1M) install command.
                    To automate Solaris 11 zone creation, use this to
                    specify the profile XML file, for example
                    `install_options=-c sc_profile.xml'.
        default: ''
        type: str

   [1mname[0m    Zone name.
           A zone name must be unique name.
           A zone name must begin with an alphanumeric character.
           The name can contain alphanumeric characters, underscores
           `_', hyphens `-', and periods `.'.
           The name cannot be longer than 64 characters.
        type: str

   path    The path where the zone will be created. This is required
           when the zone is created, but not used otherwise.
        default: null
        type: str

   root_password  The password hash for the root account. If not
                  specified, the zone's root account will not have a
                  password.
        default: null
        type: str

   sparse  Whether to create a sparse (`true') or whole root (`false')
           zone.
        default: false
        type: bool

   state   `present', configure and install the zone.
           `installed', synonym for `present'.
           `running', if the zone already exists, boot it, otherwise,
           configure and install the zone first, then boot it.
           `started', synonym for `running'.
           `stopped', shutdown a zone.
           `absent', destroy the zone.
           `configured', configure the ready so that it is to be
           attached.
           `attached', attach a zone, but do not boot it.
           `detached', shutdown and detach a zone.
        choices: [absent, attached, configured, detached, installed, present, running, started, stopped]
        default: present
        type: str

   timeout  Timeout, in seconds, for zone to boot.
        default: 600
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  Solaris 10 or 11


[1mAUTHOR[0m: Paul Markham (@pmarkham)

[1mEXAMPLES:[0m
- name: Create and install a zone, but don't boot it
  community.general.solaris_zone:
    name: zone1
    state: present
    path: /zones/zone1
    sparse: true
    root_password: Be9oX7OSwWoU.
    config: 'set autoboot=true; add net; set physical=bge0; set address=10.1.1.1; end'

- name: Create and install a zone and boot it
  community.general.solaris_zone:
    name: zone1
    state: running
    path: /zones/zone1
    root_password: Be9oX7OSwWoU.
    config: 'set autoboot=true; add net; set physical=bge0; set address=10.1.1.1; end'

- name: Boot an already installed zone
  community.general.solaris_zone:
    name: zone1
    state: running

- name: Stop a zone
  community.general.solaris_zone:
    name: zone1
    state: stopped

- name: Destroy a zone
  community.general.solaris_zone:
    name: zone1
    state: absent

- name: Detach a zone
  community.general.solaris_zone:
    name: zone1
    state: detached

- name: Configure a zone, ready to be attached
  community.general.solaris_zone:
    name: zone1
    state: configured
    path: /zones/zone1
    root_password: Be9oX7OSwWoU.
    config: 'set autoboot=true; add net; set physical=bge0; set address=10.1.1.1; end'

- name: Attach zone1
  community.general.solaris_zone:
    name: zone1
    state: attached
    attach_options: -u

