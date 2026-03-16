> MODULE [1mcommunity.general.pkgutil[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pkgutil.py)

  This module installs, updates and removes packages from the OpenCSW
  project for Solaris.
  Unlike the community.general.svr4pkg module, it will resolve and
  download dependencies.
  See https://www.opencsw.org/ for more information about the project.

[1mOPTIONS[0m (red indicates it is required):

   force   To allow the update process to downgrade packages to match
           what is present in the repository, set this to `true'.
           This is useful for rolling back to stable from testing, or
           similar operations.
        default: false
        type: bool

   [1mname[0m    The name of the package.
           When using `state=latest', this can be `'*'', which updates
           all installed packages managed by pkgutil.
        aliases: [pkg]
        elements: str
        type: list

   site    The repository path to install the package from.
           Its global definition is in `/etc/opt/csw/pkgutil.conf'.
        default: null
        type: str

   [1mstate[0m   Whether to install (`present'/`installed'), or remove
           (`absent'/`removed') packages.
           The upgrade (`latest') operation will update/install the
           packages to the latest version available.
        choices: [absent, installed, latest, present, removed]
        type: str

   update_catalog  If you always want to refresh your catalog from the
                   mirror, even when it is not stale, set this to
                   `true'.
        default: false
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - In order to check the availability of packages, the catalog cache under `/var/opt/csw/pkgutil'
          may be refreshed even in check mode.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Alexander Winkler (@dermute), David Ponessa (@scathatheworm)

[1mEXAMPLES:[0m
- name: Install a package
  community.general.pkgutil:
    name: CSWcommon
    state: present

- name: Install a package from a specific repository
  community.general.pkgutil:
    name: CSWnrpe
    site: ftp://myinternal.repo/opencsw/kiel
    state: latest

- name: Remove a package
  community.general.pkgutil:
    name: CSWtop
    state: absent

- name: Install several packages
  community.general.pkgutil:
    name:
      - CSWsudo
      - CSWtop
    state: present

- name: Update all packages
  community.general.pkgutil:
    name: '*'
    state: latest

- name: Update all packages and force versions to match latest in catalog
  community.general.pkgutil:
    name: '*'
    state: latest
    force: true

