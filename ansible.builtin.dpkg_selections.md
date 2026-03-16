> MODULE [1mansible.builtin.dpkg_selections[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/dpkg_selections.py)

  Change dpkg package selection state via `--get-selections' and
  `--set-selections'.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Name of the package.
        type: str

   [1mselection[0m  The selection state to set the package to.
        choices: [install, hold, deinstall, purge]
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: debian
        support: full

[1mNOTES:[0m
      * This module will not cause any packages to be
        installed/removed/purged, use the ansible.builtin.apt
        module for that.

[1mAUTHOR[0m: Brian Brazil (@brian-brazil)  <brian.brazil@boxever.com>

[1mEXAMPLES:[0m
- name: Prevent python from being upgraded
  ansible.builtin.dpkg_selections:
    name: python
    selection: hold

- name: Allow python to be upgraded
  ansible.builtin.dpkg_selections:
    name: python
    selection: install

