> MODULE [1mcommunity.general.mksysb[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/mksysb.py)

  This module manages a basic AIX mksysb (image) of rootvg.

[1mOPTIONS[0m (red indicates it is required):

   backup_crypt_files  Backup encrypted files.
        default: true
        type: bool

   backup_dmapi_fs  Back up DMAPI filesystem files.
        default: true
        type: bool

   create_map_files  Creates a new MAP files.
        default: false
        type: bool

   exclude_files  Excludes files using `/etc/rootvg.exclude'.
        default: false
        type: bool

   exclude_wpar_files  Excludes WPAR files.
        default: false
        type: bool

   extended_attrs  Backup extended attributes.
        default: true
        type: bool

   [1mname[0m    Backup name.
        type: str

   new_image_data  Creates a new file data.
        default: true
        type: bool

   software_packing  Exclude files from packing option listed in
                     `/etc/exclude_packing.rootvg'.
        default: false
        type: bool

   [1mstorage_path[0m  Storage path where the mksysb will stored.
        type: str

   use_snapshot  Creates backup using snapshots.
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

[1mSEE ALSO:[0m
      * `mksysb' command manual page
           Manual page for the command.
           https://www.ibm.com/docs/en/aix/7.3?topic=m-mksysb-command

[1mAUTHOR[0m: Kairo Araujo (@kairoaraujo)

[1mEXAMPLES:[0m
- name: Running a backup image mksysb
  community.general.mksysb:
    name: myserver
    storage_path: /repository/images
    exclude_files: true
    exclude_wpar_files: true

[1mRETURN VALUES:[0m

   changed  Return changed for mksysb actions as true or false.
        returned: always
        type: bool

   msg     Return message regarding the action.
        returned: always
        type: str

