> MODULE [1mcommunity.general.xbps[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/xbps.py)

  Manage packages with the XBPS package manager.

[1mOPTIONS[0m (red indicates it is required):

   accept_pubkey  Whether or not repository signing keys should be
                  automatically accepted.
        default: false
        type: bool

   name    Name of the package to install, upgrade, or remove.
        aliases: [pkg, package]
        default: null
        elements: str
        type: list

   recurse  When removing a package, also remove its dependencies,
            provided that they are not required by other packages and
            were not explicitly installed by a user.
        default: false
        type: bool

   repositories  Repository URL(s) to prepend to the repository list
                 for the package installation. The URL can be remote
                 repositories or paths for local repositories.
        default: null
        elements: str
        type: list

   root    The full path for the target root directory.
        default: null
        type: path

   state   Desired state of the package.
        choices: [present, absent, latest, installed, removed]
        default: present
        type: str

   update_cache  Whether or not to refresh the master package lists.
                 This can be run as part of a package installation or
                 as a separate step.
        default: true
        type: bool

   upgrade  Whether or not to upgrade whole system.
        default: false
        type: bool

   upgrade_xbps  Whether or not to upgrade the `xbps' package when
                 necessary. Before installing new packages, `xbps'
                 requires the user to update itself. Thus when this
                 option is set to `false', upgrades and installations
                 fail when `xbps' is not up to date.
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

[1mAUTHOR[0m: Dino Occhialini (@dinoocch), Michael Aldridge (@the-maldridge)

[1mEXAMPLES:[0m
- name: Install package foo (automatically updating the xbps package if needed)
  community.general.xbps:
    name: foo
    state: present

- name: Upgrade package foo
  community.general.xbps:
    name: foo
    state: latest
    update_cache: true

- name: Remove packages foo and bar
  community.general.xbps:
    name:
      - foo
      - bar
    state: absent

- name: Recursively remove package foo
  community.general.xbps:
    name: foo
    state: absent
    recurse: true

- name: Update package cache
  community.general.xbps:
    update_cache: true

- name: Upgrade packages
  community.general.xbps:
    upgrade: true

- name: Install a package, failing if the xbps package is out of date
  community.general.xbps:
    name: foo
    state: present
    upgrade_xbps: false

- name: Find repository keys to install into a new void system on a mounted partition
  ansible.builtin.find:
    path: /var/db/xbps/keys
    pattern: "*.plist"
  register: xbps_keys

- name: Copy repository keys to into a new void system on a mounted partition
  ansible.builtin.copy:
    remote_src: true
    src: "{{ item }}"
    dest: "/mnt/{{ item }}"
    owner: root
    group: root
    mode: "0644"
  when: xbps_keys.matched > 0
  loop: "{{ xbps_keys.files | map(attribute='path') }}"

- name: Install a new void system on a mounted partition
  community.general.xbps:
    name: base-system
    state: present
    repositories: https://repo-default.voidlinux.org/current
    root: /mnt

[1mRETURN VALUES:[0m

   msg     Message about results.
        returned: success
        sample: System Upgraded
        type: str

   packages  Packages that are affected/would be affected.
        returned: success
        sample: [ansible]
        type: list

