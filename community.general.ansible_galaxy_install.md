> MODULE [1mcommunity.general.ansible_galaxy_install[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ansible_galaxy_install.py)

  This module allows the installation of Ansible collections or roles
  using `ansible-galaxy'.

[1mOPTIONS[0m (red indicates it is required):

   dest    The path to the directory containing your collections or
           roles, according to the value of `type'.
           Please notice that `ansible-galaxy' will not install
           collections with `type=both', when `requirements_file'
           contains both roles and collections and `dest' is
           specified.
        default: null
        type: path

   force   Force overwriting existing roles and/or collections.
           It can be used for upgrading, but the module output will
           always report `changed=true'.
           Using `force=true' is mandatory when downgrading.
        default: false
        type: bool

   name    Name of the collection or role being installed.
           Versions can be specified with `ansible-galaxy' usual
           formats. For example, the collection
           `community.docker:1.6.1' or the role
           `ansistrano.deploy,3.8.0'.
           `name' and `requirements_file' are mutually exclusive.
        default: null
        type: str

   no_deps  Refrain from installing dependencies.
        default: false
        type: bool

   requirements_file  Path to a file containing a list of requirements
                      to be installed.
                      It works for `type' equals to `collection' and
                      `role'.
                      `name' and `requirements_file' are mutually
                      exclusive.
        default: null
        type: path

   state   If `state=present' then the collection or role will be
           installed. Note that the collections and roles are not
           updated with this option.
           Currently the `state=latest' is ignored unless
           `type=collection', and it will ensure the collection is
           installed and updated to the latest available version.
           Please note that `force=true' can be used to perform
           upgrade regardless of `type'.
        choices: [present, latest]
        default: present
        type: str

   [1mtype[0m    The type of installation performed by `ansible-galaxy'.
           If `type=both', then `requirements_file' must be passed and
           it may contain both roles and collections.
           Note however that the opposite is not true: if using a
           `requirements_file', then `type' can be any of the three
           choices.
        choices: [collection, role, both]
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Support for [1mAnsible 2.9/2.10[0m was removed in
        community.general 8.0.0.
      * The module will try and run using the `C.UTF-8' locale.
        If that fails, it will try `en_US.UTF-8'. If that one
        also fails, the module will fail.

[1mSEE ALSO:[0m
      * `ansible-galaxy' command manual page
           Manual page for the command.
           https://docs.ansible.com/ansible/latest/cli/ansible-galaxy.html

[1mREQUIREMENTS:[0m  ansible-core 2.11 or newer


[1mAUTHOR[0m: Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: Install collection community.network
  community.general.ansible_galaxy_install:
    type: collection
    name: community.network

- name: Install role at specific path
  community.general.ansible_galaxy_install:
    type: role
    name: ansistrano.deploy
    dest: /ansible/roles

- name: Install collections and roles together
  community.general.ansible_galaxy_install:
    type: both
    requirements_file: requirements.yml

- name: Force-install collection community.network at specific version
  community.general.ansible_galaxy_install:
    type: collection
    name: community.network:3.0.2
    force: true

[1mRETURN VALUES:[0m

   dest    The value of the `dest' parameter.
        returned: always
        type: str

   force   The value of the `force' parameter.
        returned: always
        type: bool

   installed_collections  If `requirements_file' is specified instead,
                          returns dictionary with all the collections
                          installed per path.
                          If `name' is specified, returns that
                          collection name and the version installed
                          per path.
        returned: always when installing collections
        sample:
          /custom/ansible/ansible_collections:
            community.general: 3.1.0
          /home/az/.ansible/collections/ansible_collections:
            community.docker: 1.6.0
            community.general: 3.0.2
        type: dict
        contains:

           <path>  Collections and versions for that path.
          type: dict

   installed_roles  If `requirements_file' is specified instead,
                    returns dictionary with all the roles installed
                    per path.
                    If `name' is specified, returns that role name and
                    the version installed per path.
        returned: always when installing roles
        sample:
          /custom/ansible/roles:
            ansistrano.deploy: 3.8.0
          /home/user42/.ansible/roles:
            ansistrano.deploy: 3.9.0
            baztian.xfce: v0.0.3
        type: dict
        contains:

           <path>  Roles and versions for that path.
          type: dict

   name    The value of the `name' parameter.
        returned: always
        type: str

   new_collections  New collections installed by this module.
        returned: success
        sample:
          community.docker: 1.6.1
          community.general: 3.1.0
        type: dict

   new_roles  New roles installed by this module.
        returned: success
        sample:
          ansistrano.deploy: 3.8.0
          baztian.xfce: v0.0.3
        type: dict

   requirements_file  The value of the `requirements_file' parameter.
        returned: always
        type: str

   type    The value of the `type' parameter.
        returned: always
        type: str

   version  Version of ansible-core for ansible-galaxy.
        returned: always
        sample: 2.17.4
        type: str

