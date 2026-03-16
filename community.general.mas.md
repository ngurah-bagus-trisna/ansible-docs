> MODULE [1mcommunity.general.mas[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/mas.py)

  Installs, uninstalls and updates macOS applications from the Mac App
  Store using the `mas-cli'.

[1mOPTIONS[0m (red indicates it is required):

   id      The Mac App Store identifier of the app(s) you want to
           manage.
           This can be found by running `mas search APP_NAME' on your
           machine.
        default: null
        elements: int
        type: list

   state   Desired state of the app installation.
           The `absent' value requires root permissions, also see the
           examples.
        choices: [absent, latest, present]
        default: present
        type: str

   upgrade_all  Upgrade all installed Mac App Store apps.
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

[1mREQUIREMENTS:[0m  macOS 10.11 or higher., mas-cli
        (https://github.com/mas-cli/mas) 1.5.0+
        available as `mas' in the bin path, The Apple
        ID to use already needs to be signed in to the
        Mac App Store (check with `mas account')., The
        feature of "checking if user is signed in" is
        disabled for anyone using macOS 12.0+., Users
        need to sign in to the Mac App Store GUI
        beforehand for anyone using macOS 12.0+ due to
        https://github.com/mas-cli/mas/issues/417.


[1mAUTHOR[0m: Michael Heap (@mheap), Lukas Bestle (@lukasbestle)

[1mEXAMPLES:[0m
- name: Install Keynote
  community.general.mas:
    id: 409183694
    state: present

- name: Install Divvy with command mas installed in /usr/local/bin
  community.general.mas:
    id: 413857545
    state: present
  environment:
    PATH: /usr/local/bin:{{ ansible_facts.env.PATH }}

- name: Install a list of apps
  community.general.mas:
    id:
      - 409183694 # Keynote
      - 413857545 # Divvy
    state: present

- name: Ensure the latest Keynote version is installed
  community.general.mas:
    id: 409183694
    state: latest

- name: Upgrade all installed Mac App Store apps
  community.general.mas:
    upgrade_all: true

- name: Install specific apps and also upgrade all others
  community.general.mas:
    id:
      - 409183694 # Keynote
      - 413857545 # Divvy
    state: present
    upgrade_all: true

- name: Uninstall Divvy
  community.general.mas:
    id: 413857545
    state: absent
  become: true # Uninstallation requires root permissions

