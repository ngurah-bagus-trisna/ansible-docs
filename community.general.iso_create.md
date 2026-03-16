> MODULE [1mcommunity.general.iso_create[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/iso_create.py)

  This module is used to generate ISO file with specified path of
  files.

[1mOPTIONS[0m (red indicates it is required):

   [1mdest_iso[0m  The absolute path with file name of the new generated ISO
             file on local machine.
             Will create intermediate folders when they does not
             exist.
        type: path

   interchange_level  The ISO9660 interchange level to use, it
                      dictates the rules on the names of files.
                      Levels and valid values `1', `2', `3', `4' are
                      supported.
                      The default value is level `1', which is the
                      most conservative, level `3' is recommended.
                      ISO9660 file names at interchange level `1'
                      cannot have more than 8 characters or 3
                      characters in the extension.
        choices: [1, 2, 3, 4]
        default: 1
        type: int

   joliet  Support levels and valid values are `1', `2', or `3'.
           Level `3' is by far the most common.
           If not specified, then no Joliet support is added.
        choices: [1, 2, 3]
        default: null
        type: int

   rock_ridge  Whether to make this ISO have the Rock Ridge extensions
               or not.
               Valid values are `1.09', `1.10' or `1.12', means adding
               the specified Rock Ridge version to the ISO.
               If unsure, set `1.09' to ensure maximum compatibility.
               If not specified, then not add Rock Ridge extension to
               the ISO.
        choices: ['1.09', '1.10', '1.12']
        default: null
        type: str

   [1msrc_files[0m  This is a list of absolute paths of source files or
              folders which will be contained in the new generated ISO
              file.
              Will fail if specified file or folder in `src_files'
              does not exist on local machine.
              Note: With all ISO9660 levels from 1 to 3, all file
              names are restricted to uppercase letters, numbers and
              underscores (_). File names are limited to 31
              characters, directory nesting is limited to 8 levels,
              and path names are limited to 255 characters.
        elements: path
        type: list

   udf     Whether to add UDF support to this ISO.
           If set to `true', then version 2.60 of the UDF spec is
           used.
           If not specified or set to `false', then no UDF support is
           added.
        default: false
        type: bool

   vol_ident  The volume identification string to use on the new
              generated ISO image.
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

[1mREQUIREMENTS:[0m  pycdlib


[1mAUTHOR[0m: Diane Wang (@Tomorrow9) <dianew@vmware.com>

[1mEXAMPLES:[0m
- name: Create an ISO file
  community.general.iso_create:
    src_files:
      - /root/testfile.yml
      - /root/testfolder
    dest_iso: /tmp/test.iso
    interchange_level: 3

- name: Create an ISO file with Rock Ridge extension
  community.general.iso_create:
    src_files:
      - /root/testfile.yml
      - /root/testfolder
    dest_iso: /tmp/test.iso
    rock_ridge: 1.09

- name: Create an ISO file with Joliet support
  community.general.iso_create:
    src_files:
      - ./windows_config/Autounattend.xml
    dest_iso: ./test.iso
    interchange_level: 3
    joliet: 3
    vol_ident: WIN_AUTOINSTALL

[1mRETURN VALUES:[0m

   created_iso  Created iso file path.
        returned: on success
        sample: /path/to/test.iso
        type: str

   interchange_level  Configured interchange level.
        returned: on success
        sample: 3
        type: int

   joliet  Configured Joliet support level.
        returned: on success
        sample: 3
        type: int

   rock_ridge  Configured Rock Ridge version.
        returned: on success
        sample: '1.09'
        type: str

   source_file  Configured source files or directories list.
        elements: path
        returned: on success
        sample: [/path/to/file.txt, /path/to/folder]
        type: list

   udf     Configured UDF support.
        returned: on success
        sample: false
        type: bool

   vol_ident  Configured volume identification string.
        returned: on success
        sample: OEMDRV
        type: str

