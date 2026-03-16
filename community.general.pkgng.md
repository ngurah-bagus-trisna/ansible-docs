> MODULE [1mcommunity.general.pkgng[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pkgng.py)

  Manage binary packages for FreeBSD using `pkgng' which is available
  in versions after 9.0.

[1mOPTIONS[0m (red indicates it is required):

   annotation  A list of keyvalue-pairs of the form
               `<+/-/:><key>[=<value>]'. A `+' denotes adding an
               annotation, a `-' denotes removing an annotation, and
               `:' denotes modifying an annotation. If setting or
               modifying annotations, a value must be provided.
        default: null
        elements: str
        type: list

   autoremove  Remove automatically installed packages which are no
               longer needed.
        default: false
        type: bool

   cached  Use local package base instead of fetching an updated one.
        default: false
        type: bool

   chroot  Pkg will chroot in the specified environment.
           Can not be used together with `rootdir' or `jail' options.
        default: null
        type: path

   ignore_osver  Ignore FreeBSD OS version check, useful on `-STABLE'
                 and `-CURRENT' branches.
                 Defines the `IGNORE_OSVERSION' environment variable.
        default: false
        type: bool

   jail    Pkg will execute in the given jail name or ID.
           Can not be used together with `chroot' or `rootdir'
           options.
        default: null
        type: str

   [1mname[0m    Name or list of names of packages to install/remove.
           With `name=*', `state=latest' will operate, but
           `state=present' and `state=absent' will be noops.
        aliases: [pkg]
        elements: str
        type: list

   pkgsite  For `pkgng' versions before 1.1.4, specify `packagesite'
            to use for downloading packages. If not specified, use
            settings from `/usr/local/etc/pkg.conf'.
            For newer `pkgng' versions, specify a the name of a
            repository configured in `/usr/local/etc/pkg/repos'.
        default: null
        type: str

   rootdir  For `pkgng' versions 1.5 and later, pkg will install all
            packages within the specified root directory.
            Can not be used together with `chroot' or `jail' options.
        default: null
        type: path

   state   State of the package.
        choices: [present, latest, absent]
        default: present
        type: str

   use_globs  Treat the package names as shell glob patterns.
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

[1mNOTES:[0m
      * When using pkgsite, be careful that already in cache
        packages will not be downloaded again.
      * When used with a `loop:' each package will be processed
        individually, it is much more efficient to pass the list
        directly to the `name' option.

[1mAUTHOR[0m: bleader (@bleader)

[1mEXAMPLES:[0m
- name: Install package foo
  community.general.pkgng:
    name: foo
    state: present

- name: Annotate package foo and bar
  community.general.pkgng:
    name:
      - foo
      - bar
    annotation: '+test1=baz,-test2,:test3=foobar'

- name: Remove packages foo and bar
  community.general.pkgng:
    name:
      - foo
      - bar
    state: absent

- name: Upgrade package baz
  community.general.pkgng:
    name: baz
    state: latest

- name: Upgrade all installed packages (see warning for the name option first!)
  community.general.pkgng:
    name: "*"
    state: latest

- name: Upgrade foo/bar
  community.general.pkgng:
    name: foo/bar
    state: latest
    use_globs: false

