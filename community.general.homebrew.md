> MODULE [1mcommunity.general.homebrew[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/homebrew.py)

  Manages Homebrew packages.

[1mOPTIONS[0m (red indicates it is required):

   force_formula  Force the package(s) to be treated as a formula
                  (equivalent to `brew --formula').
                  To install a cask, use the
                  community.general.homebrew_cask module.
        default: false
        type: bool

   install_options  Options flags to install a package.
        aliases: [options]
        default: null
        elements: str
        type: list

   name    A list of names of packages to install/remove.
        aliases: [formula, package, pkg]
        default: null
        elements: str
        type: list

   path    A `:' separated list of paths to search for `brew'
           executable. Since a package ([4mformula[0m in homebrew
           parlance) location is prefixed relative to the actual path
           of `brew' command, providing an alternative `brew' path
           enables managing different set of packages in an
           alternative location in the system.
        default: /usr/local/bin:/opt/homebrew/bin:/home/linuxbrew/.linuxbrew/bin
        type: path

   state   State of the package.
        choices: [absent, head, installed, latest, linked, present, removed, uninstalled, unlinked,
          upgraded]
        default: present
        type: str

   update_homebrew  Update homebrew itself first.
        default: false
        type: bool

   upgrade_all  Upgrade all homebrew packages.
        aliases: [upgrade]
        default: false
        type: bool

   upgrade_options  Option flags to upgrade.
        default: null
        elements: str
        type: list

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
      * When used with a `loop:' each package will be processed
        individually, it is much more efficient to pass the list
        directly to the `name' option.

[1mREQUIREMENTS:[0m  homebrew must already be installed on the target
        system


[1mAUTHOR[0m: Indrajit Raychaudhuri (@indrajitr), Daniel Jaouen (@danieljaouen), Andrew Dunham (@andrew-d)

[1mEXAMPLES:[0m
# Install formula foo with 'brew' in default path
- community.general.homebrew:
    name: foo
    state: present

# Install formula foo with 'brew' in alternate path (/my/other/location/bin)
- community.general.homebrew:
    name: foo
    path: /my/other/location/bin
    state: present

# Update homebrew first and install formula foo with 'brew' in default path
- community.general.homebrew:
    name: foo
    state: present
    update_homebrew: true

# Update homebrew first and upgrade formula foo to latest available with 'brew' in default path
- community.general.homebrew:
    name: foo
    state: latest
    update_homebrew: true

# Update homebrew and upgrade all packages
- community.general.homebrew:
    update_homebrew: true
    upgrade_all: true

# Miscellaneous other examples
- community.general.homebrew:
    name: foo
    state: head

- community.general.homebrew:
    name: foo
    state: linked

- community.general.homebrew:
    name: foo
    state: absent

- community.general.homebrew:
    name: foo,bar
    state: absent

- community.general.homebrew:
    name: foo
    state: present
    install_options: with-baz,enable-debug

- name: Install formula foo with 'brew' from cask
  community.general.homebrew:
    name: homebrew/cask/foo
    state: present

- name: Use ignore-pinned option while upgrading all
  community.general.homebrew:
    upgrade_all: true
    upgrade_options: ignore-pinned

- name: Force installing a formula whose name is also a cask name
  community.general.homebrew:
    name: ambiguous_formula
    state: present
    force_formula: true

[1mRETURN VALUES:[0m

   changed_pkgs  List of package names which are changed after module
                 run.
        returned: success
        sample: [git, git-cola]
        type: list

   msg     If the cache was updated or not.
        returned: always
        sample: 'Changed: 0, Unchanged: 2'
        type: str

   unchanged_pkgs  List of package names which are unchanged after
                   module run.
        returned: success
        sample: [awscli, ag]
        type: list

