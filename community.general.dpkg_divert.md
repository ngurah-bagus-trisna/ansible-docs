> MODULE [1mcommunity.general.dpkg_divert[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/dpkg_divert.py)

  A diversion is for `dpkg' the knowledge that only a given package
  (or the local administrator) is allowed to install a file at a given
  location. Other packages shipping their own version of this file
  will be forced to `divert' it, that is to install it at another
  location. It allows one to keep changes in a file provided by a
  debian package by preventing it being overwritten on package
  upgrade.
  This module manages diversions of debian packages files using the
  `dpkg-divert' commandline tool. It can either create or remove a
  diversion for a given file, but also update an existing diversion to
  modify its `holder' and/or its `divert' location.

[1mOPTIONS[0m (red indicates it is required):

   divert  The location where the versions of file will be diverted.
           Default is to add suffix `.distrib' to the file path.
           This parameter is ignored when `state=absent'.
        default: null
        type: path

   force   When `rename=true' and `force=true', renaming is performed
           even if the target of the renaming exists, in other words
           the existing contents of the file at this location will be
           lost.
           This parameter is ignored when `rename=false'.
        default: false
        type: bool

   holder  The name of the package whose copy of file is not diverted,
           also known as the diversion holder or the package the
           diversion belongs to.
           The actual package does not have to be installed or even to
           exist for its name to be valid. If not specified, the
           diversion is hold by 'LOCAL', that is reserved by/for dpkg
           for local diversions.
           This parameter is ignored when `state=absent'.
        default: null
        type: str

   [1mpath[0m    The original and absolute path of the file to be diverted
           or undiverted. This path is unique, in other words it is
           not possible to get two diversions for the same `path'.
        type: path

   rename  Actually move the file aside (when `state=present') or back
           (when `state=absent'), but only when changing the state of
           the diversion. This parameter has no effect when attempting
           to add a diversion that already exists or when removing an
           unexisting one.
           Unless `force=true', renaming fails if the destination file
           already exists (this lock being a dpkg-divert feature, and
           bypassing it being a module feature).
        default: false
        type: bool

   state   When `state=absent', remove the diversion of the specified
           `path'; when `state=present', create the diversion if it
           does not exist, or update its package `holder' or `divert'
           location, if it already exists.
        choices: [absent, present]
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
        support: full

[1mREQUIREMENTS:[0m  dpkg-divert >= 1.15.0 (Debian family)


[1mAUTHOR[0m: quidame (@quidame)

[1mEXAMPLES:[0m
- name: Divert /usr/bin/busybox to /usr/bin/busybox.distrib and keep file in place
  community.general.dpkg_divert:
    path: /usr/bin/busybox

- name: Divert /usr/bin/busybox by package 'branding'
  community.general.dpkg_divert:
    path: /usr/bin/busybox
    holder: branding

- name: Divert and rename busybox to busybox.dpkg-divert
  community.general.dpkg_divert:
    path: /usr/bin/busybox
    divert: /usr/bin/busybox.dpkg-divert
    rename: true

- name: Remove the busybox diversion and move the diverted file back
  community.general.dpkg_divert:
    path: /usr/bin/busybox
    state: absent
    rename: true
    force: true

[1mRETURN VALUES:[0m

   commands  The dpkg-divert commands ran internally by the module.
        elements: str
        returned: on_success
        sample: /usr/bin/dpkg-divert --no-rename --remove /etc/foobarrc
        type: list

   diversion  The status of the diversion after task execution.
        returned: always
        sample:
          divert: /etc/foobarrc.distrib
          holder: LOCAL
          path: /etc/foobarrc
          state: present
        type: dict
        contains:

           divert  The location of the diverted file.
          type: str

           holder  The package holding the diversion.
          type: str

           path  The path of the file to divert/undivert.
          type: str

           state  The state of the diversion.
          type: str

   messages  The dpkg-divert relevant messages (stdout or stderr).
        elements: str
        returned: on_success
        sample: Removing 'local diversion of /etc/foobarrc to /etc/foobarrc.distrib'
        type: list

