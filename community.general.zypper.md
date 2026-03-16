> MODULE [1mcommunity.general.zypper[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/zypper.py)

  Manage packages on SUSE and openSUSE using the zypper and rpm tools.
  Also supports transactional updates, by running zypper inside
  `/sbin/transactional-update --continue --drop-if-no-change --quiet
  run'.

[1mOPTIONS[0m (red indicates it is required):

   allow_vendor_change  Adds `--allow_vendor_change' option to
                        [4mzypper[0m dist-upgrade command.
        default: false
        type: bool

   clean_deps  Adds `--clean-deps' option to [4mzypper[0m remove
               command.
        default: false
        type: bool

   disable_gpg_check  Whether to disable to GPG signature checking of
                      the package signature being installed. Has an
                      effect only if `state' is `present' or `latest'.
        default: false
        type: bool

   disable_recommends  Corresponds to the `--no-recommends' option for
                       [4mzypper[0m. Default behavior (`true')
                       modifies zypper's default behavior; `false'
                       does install recommended packages.
        default: true
        type: bool

   extra_args  Add additional options to `zypper' command.
               Options should be supplied in a single line as if given
               in the command line.
        default: null
        type: str

   extra_args_precommand  Add additional global target options to
                          `zypper'.
                          Options should be supplied in a single line
                          as if given in the command line.
        default: null
        type: str

   force   Adds `--force' option to [4mzypper[0m. Allows to
           downgrade packages and change vendor or architecture.
        default: false
        type: bool

   force_resolution  Adds `--force-resolution' option to
                     [4mzypper[0m. Allows to (un)install packages
                     with conflicting requirements (resolver chooses a
                     solution).
        default: false
        type: bool

   [1mname[0m    Package name `name' or package specifier or a list of
           either.
           Can include a version like `name=1.0', `name>3.4' or
           `name<=2.7'. If a version is given, `oldpackage' is implied
           and zypper is allowed to update the package within the
           version range given.
           You can also pass a URL or a local path to a rpm file.
           When using `state=latest', this can be `*', which updates
           all installed packages.
        aliases: [pkg]
        elements: str
        type: list

   oldpackage  Adds `--oldpackage' option to [4mzypper[0m. Allows to
               downgrade packages with less side-effects than force.
               This is implied as soon as a version is specified as
               part of the package name.
        default: false
        type: bool

   quiet   Adds `--quiet' option to [4mzypper[0m install/update
           command.
        default: true
        type: bool

   replacefiles  Adds `--replacefiles' option to [4mzypper[0m
                 install/update command.
        default: false
        type: bool

   simple_errors  When set to `true', provide a simplified error
                  output (parses only the `<message>' tag text in the
                  XML output).
        default: false
        type: bool

   state   `present' makes sure the package is installed.
           `latest' makes sure the latest version of the package is
           installed.
           `absent' makes sure the specified package is not installed.
           `dist-upgrade' makes sure the latest version of all
           installed packages from all enabled repositories is
           installed.
           When using `dist-upgrade', `name' should be `*'.
        choices: [present, latest, absent, dist-upgrade, installed, removed]
        default: present
        type: str

   type    The type of package to be operated on.
        choices: [package, patch, pattern, product, srcpackage, application]
        default: package
        type: str

   update_cache  Run the equivalent of `zypper refresh' before the
                 operation. Disabled in check mode.
        aliases: [refresh]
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
        support: full

[1mNOTES:[0m
      * When used with a `loop:' each package is processed
        individually, it is much more efficient to pass the list
        directly to the `name' option.

[1mREQUIREMENTS:[0m  zypper >= 1.0  # included in openSUSE >= 11.1 or
        SUSE Linux Enterprise Server/Desktop >= 11.0,
        python-xml, rpm


[1mAUTHOR[0m: Patrick Callahan (@dirtyharrycallahan), Alexander Gubin (@alxgu), Thomas O'Donnell (@andytom), Robin Roth (@robinro), Andrii Radyk (@AnderEnder)

[1mEXAMPLES:[0m
- name: Install nmap
  community.general.zypper:
    name: nmap
    state: present

- name: Install apache2 with recommended packages
  community.general.zypper:
    name: apache2
    state: present
    disable_recommends: false

- name: Apply a given patch
  community.general.zypper:
    name: openSUSE-2016-128
    state: present
    type: patch

- name: Remove the nmap package
  community.general.zypper:
    name: nmap
    state: absent

- name: Install the nginx rpm from a remote repo
  community.general.zypper:
    name: 'http://nginx.org/packages/sles/12/x86_64/RPMS/nginx-1.8.0-1.sles12.ngx.x86_64.rpm'
    state: present

- name: Install local rpm file
  community.general.zypper:
    name: /tmp/fancy-software.rpm
    state: present

- name: Update all packages
  community.general.zypper:
    name: '*'
    state: latest

- name: Install latest packages but dump error messages in a simplified format
  community.general.zypper:
    name: '*'
    state: latest
    simple_errors: true
    quiet: false

- name: Apply all available patches
  community.general.zypper:
    name: '*'
    state: latest
    type: patch

- name: Perform a dist-upgrade with additional arguments
  community.general.zypper:
    name: '*'
    state: dist-upgrade
    allow_vendor_change: true
    extra_args: '--allow-arch-change'

- name: Perform a installation of nmap with the install option replacefiles
  community.general.zypper:
    name: 'nmap'
    state: latest
    replacefiles: true

- name: Refresh repositories and update package openssl
  community.general.zypper:
    name: openssl
    state: present
    update_cache: true

- name: "Install specific version (possible comparisons: <, >, <=, >=, =)"
  community.general.zypper:
    name: 'docker>=1.10'
    state: present

- name: Wait 20 seconds to acquire the lock before failing
  community.general.zypper:
    name: mosh
    state: present
  environment:
    ZYPP_LOCK_TIMEOUT: 20

