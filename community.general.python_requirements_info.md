> MODULE [1mcommunity.general.python_requirements_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/python_requirements_info.py)

  Get info about available Python requirements on the target host,
  including listing required libraries and gathering versions.

[1mOPTIONS[0m (red indicates it is required):

   dependencies  A list of version-likes or module names to check for
                 installation. Supported operators: `<', `>', `<=',
                 `>=', or `=='.
                 The bare module name like `ansible', the module with
                 a specific version like `boto3==1.6.1', or a partial
                 version like `requests>2' are all valid
                 specifications.
        default: []
        elements: str
        type: list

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

[1mAUTHOR[0m: Will Thames (@willthames), Ryan Scott Brown (@ryansb)

[1mEXAMPLES:[0m
- name: Show python lib/site paths
  community.general.python_requirements_info:

- name: Check for modern boto3 and botocore versions
  community.general.python_requirements_info:
    dependencies:
      - boto3>1.6
      - botocore<2

[1mRETURN VALUES:[0m

   mismatched  A dictionary of dependencies that did not satisfy the
               desired version.
        returned: always
        sample:
          botocore:
            desired: botocore>2
            installed: 1.10.60
        type: dict

   not_found  A list of packages that could not be imported at all,
              and are not installed.
        returned: always
        sample: [boto4, requests]
        type: list

   python  Path to the Python interpreter used.
        returned: always
        sample: /usr/local/opt/python@2/bin/python2.7
        type: str

   python_system_path  List of paths Python is looking for modules in.
        returned: always
        sample: [/usr/local/opt/python@2/site-packages/, /usr/lib/python/site-packages/]
        type: list

   python_version  Version of Python.
        returned: always
        sample: '2.7.15 (default, May  1 2018, 16:44:08)
        
          [GCC 4.2.1 Compatible Apple LLVM 9.1.0 (clang-902.0.39.1)]'
        type: str

   python_version_info  Breakdown version of Python.
        returned: always
        type: dict
        contains:

           major  The `major' component of the python interpreter
                  version.
          returned: always
          sample: 3
          type: int

           micro  The `micro' component of the python interpreter
                  version.
          returned: always
          sample: 10
          type: int

           minor  The `minor' component of the python interpreter
                  version.
          returned: always
          sample: 8
          type: int

           releaselevel  The `releaselevel' component of the python
                         interpreter version.
          returned: always
          sample: final
          type: str

           serial  The `serial' component of the python interpreter
                   version.
          returned: always
          sample: 0
          type: int

   valid   A dictionary of dependencies that matched their desired
           versions. If no version was specified, then `desired' will
           be `null'.
        returned: always
        sample:
          boto3:
            desired: null
            installed: 1.7.60
          botocore:
            desired: botocore<2
            installed: 1.10.60
        type: dict

