> MODULE [1mcommunity.general.macports[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/macports.py)

  Manages MacPorts packages (ports).

[1mOPTIONS[0m (red indicates it is required):

   name    A list of port names.
        aliases: [port]
        default: null
        elements: str
        type: list

   selfupdate  Update Macports and the ports tree, either prior to
               installing ports or as a separate step.
               Equivalent to running `port selfupdate'.
        aliases: [update_cache, update_ports]
        default: false
        type: bool

   state   Indicates the desired state of the port.
        choices: [present, absent, active, inactive, installed, removed]
        default: present
        type: str

   upgrade  Upgrade all outdated ports, either prior to installing
            ports or as a separate step.
            Equivalent to running `port upgrade outdated'.
        default: false
        type: bool

   variant  A port variant specification.
            `variant' is only supported with `state=installed' and
            `state=present'.
        aliases: [variants]
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Jimmy Tang (@jcftang)

[1mEXAMPLES:[0m
- name: Install the foo port
  community.general.macports:
    name: foo

- name: Install the universal, x11 variant of the foo port
  community.general.macports:
    name: foo
    variant: +universal+x11

- name: Install a list of ports
  community.general.macports:
    name: "{{ ports }}"
  vars:
    ports:
      - foo
      - foo-tools

- name: Update Macports and the ports tree, then upgrade all outdated ports
  community.general.macports:
    selfupdate: true
    upgrade: true

- name: Update Macports and the ports tree, then install the foo port
  community.general.macports:
    name: foo
    selfupdate: true

- name: Remove the foo port
  community.general.macports:
    name: foo
    state: absent

- name: Activate the foo port
  community.general.macports:
    name: foo
    state: active

- name: Deactivate the foo port
  community.general.macports:
    name: foo
    state: inactive

