> MODULE [1mcommunity.general.homebrew_cask[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/homebrew_cask.py)

  Manages Homebrew casks.

[1mOPTIONS[0m (red indicates it is required):

   accept_external_apps  Allow external apps.
        default: false
        type: bool

   greedy  Upgrade casks that auto update.
           Passes `--greedy' to `brew outdated --cask' when checking
           if an installed cask has a newer version available, or to
           `brew upgrade --cask' when upgrading all casks.
        default: false
        type: bool

   install_options  Options flags to install a package.
        aliases: [options]
        default: null
        elements: str
        type: list

   name    Name of cask to install or remove.
        aliases: [cask, package, pkg]
        default: null
        elements: str
        type: list

   path    ':' separated list of paths to search for 'brew'
           executable.
        default: /usr/local/bin:/opt/homebrew/bin
        type: path

   state   State of the cask.
        choices: [absent, installed, latest, present, removed, uninstalled, upgraded]
        default: present
        type: str

   sudo_password  The sudo password to be passed to `SUDO_ASKPASS'.
        default: null
        type: str

   update_homebrew  Update homebrew itself first.
                    Note that `brew cask update' is a synonym for
                    `brew update'.
        default: false
        type: bool

   upgrade_all  Upgrade all casks.
                Mutually exclusive with `upgraded' state.
        aliases: [upgrade]
        default: false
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

[1mAUTHOR[0m: Indrajit Raychaudhuri (@indrajitr), Daniel Jaouen (@danieljaouen), Enric Lluelles (@enriclluelles)

[1mEXAMPLES:[0m
- name: Install cask
  community.general.homebrew_cask:
    name: alfred
    state: present

- name: Remove cask
  community.general.homebrew_cask:
    name: alfred
    state: absent

- name: Install cask with install options
  community.general.homebrew_cask:
    name: alfred
    state: present
    install_options: 'appdir=/Applications'

- name: Install cask with install options
  community.general.homebrew_cask:
    name: alfred
    state: present
    install_options: 'debug,appdir=/Applications'

- name: Install cask with force option
  community.general.homebrew_cask:
    name: alfred
    state: present
    install_options: force

- name: Allow external app
  community.general.homebrew_cask:
    name: alfred
    state: present
    accept_external_apps: true

- name: Remove cask with force option
  community.general.homebrew_cask:
    name: alfred
    state: absent
    install_options: force

- name: Upgrade all casks
  community.general.homebrew_cask:
    upgrade_all: true

- name: Upgrade all casks with greedy option
  community.general.homebrew_cask:
    upgrade_all: true
    greedy: true

- name: Upgrade given cask with force option
  community.general.homebrew_cask:
    name: alfred
    state: upgraded
    install_options: force

- name: Upgrade cask with greedy option
  community.general.homebrew_cask:
    name: 1password
    state: upgraded
    greedy: true

- name: Using sudo password for installing cask
  community.general.homebrew_cask:
    name: wireshark
    state: present
    sudo_password: "{{ ansible_become_pass }}"

