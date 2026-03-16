> MODULE [1mcommunity.general.iso_extract[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/iso_extract.py)

  This module has two possible ways of operation.
  If 7zip is installed on the system, this module extracts files from
  an ISO into a temporary directory and copies files to a given
  destination, if needed.
  If the user has mount-capabilities (CAP_SYS_ADMIN on Linux) this
  module mounts the ISO image to a temporary location, and copies
  files to a given destination, if needed.

[1mOPTIONS[0m (red indicates it is required):

   [1mdest[0m    The destination directory to extract files to.
        type: path

   executable  The path to the `7z' executable to use for extracting
               files from the ISO.
               If not provided, it will assume the value `7z'.
        default: null
        type: path

   [1mfiles[0m   A list of files to extract from the image.
           Extracting directories does not work.
        elements: str
        type: list

   force   If `true', which will replace the remote file when contents
           are different than the source.
           If `false', the file will only be extracted and copied if
           the destination does not already exist.
        default: true
        type: bool

   [1mimage[0m   The ISO image to extract files from.
        aliases: [path, src]
        type: path

   password  Password used to decrypt files from the ISO.
             Will only be used if 7z is used.
             The password is used as a command line argument to 7z.
             This is a [1mpotential security risk[0m that allows
             passwords to be revealed if someone else can list running
             processes on the same machine in the right moment.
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

[1mNOTES:[0m
      * Only the file checksum (content) is taken into account
        when extracting files from the ISO image. If
        `force=false', only checks the presence of the file.

[1mREQUIREMENTS:[0m  Either 7z (from `7zip' or `p7zip' package), Or mount
        capabilities (root-access, or CAP_SYS_ADMIN
        capability on Linux)


[1mAUTHOR[0m: Jeroen Hoekx (@jhoekx), Matt Robinson (@ribbons), Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Extract kernel and ramdisk from a LiveCD
  community.general.iso_extract:
    image: /tmp/rear-test.iso
    dest: /tmp/virt-rear/
    files:
      - isolinux/kernel
      - isolinux/initrd.cgz

