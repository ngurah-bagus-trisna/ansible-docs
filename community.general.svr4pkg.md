> MODULE [1mcommunity.general.svr4pkg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/svr4pkg.py)

  Manages SVR4 packages on Solaris 10 and 11.
  These were the native packages on Solaris <= 10 and are available as
  a legacy feature in Solaris 11.
  Note that this is a very basic packaging system. It will not enforce
  dependencies on install or remove.

[1mOPTIONS[0m (red indicates it is required):

   category  Install/Remove category instead of a single package.
        default: false
        type: bool

   [1mname[0m    Package name, for example `SUNWcsr'.
        type: str

   proxy   HTTP[s] proxy to be used if `src' is a URL.
        default: null
        type: str

   response_file  Specifies the location of a response file to be used
                  if package expects input on install.
        default: null
        type: str

   src     Specifies the location to install the package from.
           Required when `state=present'.
           Can be any path acceptable to the `pkgadd' command's `-d'
           option. For example: `somefile.pkg', `/dir/with/pkgs',
           `http://server/mypkgs.pkg'.
           If using a file or directory, they must already be
           accessible by the host. See the ansible.builtin.copy module
           for a way to get them there.
        default: null
        type: str

   [1mstate[0m   Whether to install (`present'), or remove (`absent') a
           package.
           If the package is to be installed, then `src' is required.
           The SVR4 package system does not provide an upgrade
           operation. You need to uninstall the old, then install the
           new package.
        choices: [present, absent]
        type: str

   zone    Whether to install the package only in the current zone, or
           install it into all zones.
           The installation into all zones works only if you are
           working with the global zone.
        choices: [current, all]
        default: all
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Boyd Adamson (@brontitall)

[1mEXAMPLES:[0m
- name: Install a package from an already copied file
  community.general.svr4pkg:
    name: CSWcommon
    src: /tmp/cswpkgs.pkg
    state: present

- name: Install a package directly from an http site
  community.general.svr4pkg:
    name: CSWpkgutil
    src: 'http://get.opencsw.org/now'
    state: present
    zone: current

- name: Install a package with a response file
  community.general.svr4pkg:
    name: CSWggrep
    src: /tmp/third-party.pkg
    response_file: /tmp/ggrep.response
    state: present

- name: Ensure that a package is not installed
  community.general.svr4pkg:
    name: SUNWgnome-sound-recorder
    state: absent

- name: Ensure that a category is not installed
  community.general.svr4pkg:
    name: FIREFOX
    state: absent
    category: true

