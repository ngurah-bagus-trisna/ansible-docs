> MODULE [1mcommunity.general.zypper_repository_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/zypper_repository_info.py)

  List Zypper repositories on SUSE and openSUSE.

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * For info about packages, use the module
        ansible.builtin.package_facts.

[1mREQUIREMENTS:[0m  zypper >= 1.0  (included in openSUSE >= 11.1 or SUSE
        Linux Enterprise Server/Desktop >= 11.0),
        python-xml


[1mAUTHOR[0m: Tobias Zeuch (@TobiasZeuch181)

[1mEXAMPLES:[0m
- name: List registered repositories and store in variable repositories
  community.general.zypper_repository_info: {}
  register: repodatalist

[1mRETURN VALUES:[0m

   repodatalist  A list of repository descriptions like it is returned
                 by the command `zypper repos'.
        elements: dict
        returned: always
        type: list
        contains:

           alias  The alias of the repository.
          sample: SLE-Product-SLES
          type: str

           autorefresh  Indicates, if autorefresh is enabled on the
                        repository.
          sample: '1'
          type: int

           enabled  Indicates, if the repository is enabled.
          sample: '1'
          type: int

           gpgcheck  Indicates, if the GPG signature of the repository
                     meta data is checked.
          sample: '1'
          type: int

           name  The name of the repository.
          sample: SLE-Product-SLES
          type: str

           priority  The priority of the repository.
          sample: '99'
          type: int

           url  The URL of the repository on the internet.
          sample: http://repo:50000/repo/SUSE/Products/SLE-Product-SLES/15-SP2/x86_64/product
          type: str

