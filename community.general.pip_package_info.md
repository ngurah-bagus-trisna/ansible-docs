> MODULE [1mcommunity.general.pip_package_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/pip_package_info.py)

  Return information about installed pip packages.

[1mOPTIONS[0m (red indicates it is required):

   clients  A list of the pip executables that will be used to get the
            packages. They can be supplied with the full path or just
            the executable name, for example `pip3.7'.
        default: [pip]
        elements: path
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

[1mREQUIREMENTS:[0m  pip >= 20.3b1 (necessary for the `--format' option),
        The requested `pip' executables must be
        installed on the target.


[1mAUTHOR[0m: Matthew Jones (@matburt), Brian Coca (@bcoca), Adam Miller (@maxamillion)

[1mEXAMPLES:[0m
- name: Just get the list from default pip
  community.general.pip_package_info:

- name: Get the facts for default pip, pip2 and pip3.6
  community.general.pip_package_info:
    clients: ['pip', 'pip2', 'pip3.6']

- name: Get from specific paths (virtualenvs?)
  community.general.pip_package_info:
    clients: '/home/me/projec42/python/pip3.5'

[1mRETURN VALUES:[0m

   packages  A dictionary of installed package data.
        returned: always
        type: dict
        contains:

           python  A dictionary with each pip client which then
                   contains a list of dicts with python package
                   information.
          returned: always
          sample:
            packages:
              pip:
                Babel:
                - name: Babel
                  source: pip
                  version: 2.6.0
                Flask:
                - name: Flask
                  source: pip
                  version: 1.0.2
                Flask-SQLAlchemy:
                - name: Flask-SQLAlchemy
                  source: pip
                  version: 2.3.2
                Jinja2:
                - name: Jinja2
                  source: pip
                  version: '2.10'
          type: dict

