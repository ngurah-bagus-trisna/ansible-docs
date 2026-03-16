> MODULE [1mcommunity.general.openbsd_pkg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/openbsd_pkg.py)

  Manage packages on OpenBSD using the pkg tools.

[1mOPTIONS[0m (red indicates it is required):

   build   Build the package from source instead of downloading and
           installing a binary. Requires that the port source tree is
           already installed. Automatically builds and installs the
           `sqlports' package, if it is not already installed.
           Mutually exclusive with `snapshot'.
        default: false
        type: bool

   clean   When updating or removing packages, delete the extra
           configuration file(s) in the old packages which are
           annotated with `@extra' in the packaging-list.
        default: false
        type: bool

   [1mname[0m    A name or a list of names of the packages.
        elements: str
        type: list

   ports_dir  When used in combination with the `build' option, allows
              overriding the default ports source directory.
        default: /usr/ports
        type: path

   quick   Replace or delete packages quickly; do not bother with
           checksums before removing normal files.
        default: false
        type: bool

   snapshot  Force `%c' and `%m' to expand to `snapshots', even on a
             release kernel.
             Mutually exclusive with `build'.
        default: false
        type: bool

   state   `present' will make sure the package is installed.
           `latest' will make sure the latest version of the package
           is installed.
           `absent' will make sure the specified package is not
           installed.
        choices: [absent, latest, present, installed, removed]
        default: present
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - Only works when check mode is not enabled.
        support: partial
        version_added: 9.1.0
        version_added_collection: community.general

[1mNOTES:[0m
      * When used with a `loop:' each package will be processed
        individually, it is much more efficient to pass the list
        directly to the `name' option.

[1mAUTHOR[0m: Patrik Lundin (@eest)

[1mEXAMPLES:[0m
- name: Make sure nmap is installed
  community.general.openbsd_pkg:
    name: nmap
    state: present

- name: Make sure nmap is the latest version
  community.general.openbsd_pkg:
    name: nmap
    state: latest

- name: Make sure nmap is not installed
  community.general.openbsd_pkg:
    name: nmap
    state: absent

- name: Make sure nmap is installed, build it from source if it is not
  community.general.openbsd_pkg:
    name: nmap
    state: present
    build: true

- name: Specify a pkg flavour with '--'
  community.general.openbsd_pkg:
    name: vim--no_x11
    state: present

- name: Specify the default flavour to avoid ambiguity errors
  community.general.openbsd_pkg:
    name: vim--
    state: present

- name: Specify a package branch (requires at least OpenBSD 6.0)
  community.general.openbsd_pkg:
    name: python%3.5
    state: present

- name: Update all packages on the system
  community.general.openbsd_pkg:
    name: '*'
    state: latest

- name: Purge a package and its configuration files
  community.general.openbsd_pkg:
    name: mpd
    clean: true
    state: absent

- name: Quickly remove a package without checking checksums
  community.general.openbsd_pkg:
    name: qt5
    quick: true
    state: absent

