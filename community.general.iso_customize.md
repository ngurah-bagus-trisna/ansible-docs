> MODULE [1mcommunity.general.iso_customize[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/iso_customize.py)

  This module is used to add/remove/change files in ISO file.
  The file inside ISO will be overwritten if it exists by option
  `add_files'.

[1mOPTIONS[0m (red indicates it is required):

   add_files  Allows to add and replace files in the ISO file.
              Will create intermediate folders inside the ISO file
              when they do not exist.
        default: []
        elements: dict
        type: list
        suboptions:

           [1mdest_file[0m  The absolute path of the file inside the ISO
                      file.
          type: str

           [1msrc_file[0m  The path with file name on the machine the module
                     is executed on.
          type: path

   delete_files  Absolute paths for files inside the ISO file that
                 should be removed.
        default: []
        elements: str
        type: list

   [1mdest_iso[0m  The path of the customized ISO file.
        type: path

   [1msrc_iso[0m  This is the path of source ISO file.
        type: path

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
      * The `pycdlib' library states it supports Python 2.7 and
        3.4+.
      * The function `add_file' in pycdlib will overwrite the
        existing file in ISO with type ISO9660 / Rock Ridge 1.12
        / Joliet / UDF. But it will not overwrite the existing
        file in ISO with Rock Ridge 1.09 / 1.10. So we take
        workaround "delete the existing file and then add file
        for ISO with Rock Ridge".

[1mREQUIREMENTS:[0m  pycdlib


[1mAUTHOR[0m: Yuhua Zou (@ZouYuhua) <zouy@vmware.com>

[1mEXAMPLES:[0m
- name: "Customize ISO file"
  community.general.iso_customize:
    src_iso: "/path/to/ubuntu-22.04-desktop-amd64.iso"
    dest_iso: "/path/to/ubuntu-22.04-desktop-amd64-customized.iso"
    delete_files:
      - "/boot.catalog"
    add_files:
      - src_file: "/path/to/grub.cfg"
        dest_file: "/boot/grub/grub.cfg"
      - src_file: "/path/to/ubuntu.seed"
        dest_file: "/preseed/ubuntu.seed"
  register: customize_iso_result

[1mRETURN VALUES:[0m

   dest_iso  Path of the customized ISO file.
        returned: on success
        sample: /path/to/customized.iso
        type: str

   src_iso  Path of source ISO file.
        returned: on success
        sample: /path/to/file.iso
        type: str

