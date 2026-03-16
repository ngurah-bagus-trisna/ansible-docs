> MODULE [1mcommunity.general.urpmi[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/urpmi.py)

  Manages packages with `urpmi' (such as for Mageia or Mandriva).

[1mOPTIONS[0m (red indicates it is required):

   force   Assume "yes" is the answer to any question urpmi has to
           ask. Corresponds to the `--force' option for `urpmi'.
        default: true
        type: bool

   [1mname[0m    A list of package names to install, upgrade or remove.
        aliases: [package, pkg]
        elements: str
        type: list

   no_recommends  Corresponds to the `--no-recommends' option for
                  `urpmi'.
        default: true
        type: bool

   root    Specifies an alternative install root, relative to which
           all packages are installed. Corresponds to the `--root'
           option for `urpmi'.
        aliases: [installroot]
        default: null
        type: str

   state   Indicates the desired package state.
        choices: [absent, present, installed, removed]
        default: present
        type: str

   update_cache  Update the package database first `urpmi.update -a'.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Philippe Makowski (@pmakowski)

[1mEXAMPLES:[0m
- name: Install package foo
  community.general.urpmi:
    pkg: foo
    state: present

- name: Remove package foo
  community.general.urpmi:
    pkg: foo
    state: absent

- name: Remove packages foo and bar
  community.general.urpmi:
    pkg: foo,bar
    state: absent

- name: Update the package database (urpmi.update -a -q) and install bar (bar will be the updated if a newer version exists)
- community.general.urpmi:
    name: bar
    state: present
    update_cache: true

