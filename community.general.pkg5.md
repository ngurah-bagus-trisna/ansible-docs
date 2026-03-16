> MODULE [1mcommunity.general.pkg5[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pkg5.py)

  IPS packages are the native packages in Solaris 11 and higher.

[1mOPTIONS[0m (red indicates it is required):

   accept_licenses  Accept any licences.
        aliases: [accept, accept_licences]
        default: false
        type: bool

   be_name  Creates a new boot environment with the given name.
        default: null
        type: str

   [1mname[0m    An FRMI of the package(s) to be installed/removed/updated.
           Multiple packages may be specified, separated by `,'.
        elements: str
        type: list

   refresh  Refresh publishers before execution.
        default: true
        type: bool

   state   Whether to install (`present', `latest'), or remove
           (`absent') a package.
        choices: [absent, latest, present, installed, removed, uninstalled]
        default: present
        type: str

   verbose  Set to `true' to disable quiet execution.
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

[1mNOTES:[0m
      * The naming of IPS packages is explained at
        http://www.oracle.com/technetwork/articles/servers-storage-admin/ips-package-versioning-2232906.html.

[1mAUTHOR[0m: Peter Oliver (@mavit)

[1mEXAMPLES:[0m
- name: Install Vim
  community.general.pkg5:
    name: editor/vim

- name: Install Vim without refreshing publishers
  community.general.pkg5:
    name: editor/vim
    refresh: false

- name: Remove finger daemon
  community.general.pkg5:
    name: service/network/finger
    state: absent

- name: Install several packages at once
  community.general.pkg5:
    name:
      - /file/gnu-findutils
      - /text/gnu-grep

