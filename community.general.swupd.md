> MODULE [1mcommunity.general.swupd[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/swupd.py)

  Manages updates and bundles with the swupd bundle manager, which is
  used by the Clear Linux Project for Intel Architecture.

[1mOPTIONS[0m (red indicates it is required):

   contenturl  URL pointing to the contents of available bundles. If
               not specified, the contents are retrieved from
               clearlinux.org.
        default: null
        type: str

   format  The format suffix for version file downloads. For example
           `1', `2', `3', and so on, or the special value `staging'.
           If not specified, the default format is used.
        default: null
        type: str

   manifest  The manifest contains information about the bundles at
             certain version of the OS. Specify a Manifest version to
             verify against that version or leave unspecified to
             verify against the current version.
        aliases: [release, version]
        default: null
        type: int

   name    Name of the (I)bundle to install or remove.
        aliases: [bundle]
        default: null
        type: str

   state   Indicates the desired (I)bundle state. `present' ensures
           the bundle is installed while `absent' ensures the
           (I)bundle is not installed.
        choices: [present, absent]
        default: present
        type: str

   update  Updates the OS to the latest version.
        default: false
        type: bool

   url     Overrides both `contenturl' and `versionurl'.
        default: null
        type: str

   verify  Verify content for OS version.
        default: false
        type: bool

   versionurl  URL for version string download.
        default: null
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

[1mAUTHOR[0m: Alberto Murillo (@albertomurillo)

[1mEXAMPLES:[0m
- name: Update the OS to the latest version
  community.general.swupd:
    update: true

- name: Installs the "foo" bundle
  community.general.swupd:
    name: foo
    state: present

- name: Removes the "foo" bundle
  community.general.swupd:
    name: foo
    state: absent

- name: Check integrity of filesystem
  community.general.swupd:
    verify: true

- name: Downgrade OS to release 12920
  community.general.swupd:
    verify: true
    manifest: 12920

[1mRETURN VALUES:[0m

   stderr  `stderr' of `swupd'.
        returned: always
        type: str

   stdout  `stdout' of `swupd'.
        returned: always
        type: str

