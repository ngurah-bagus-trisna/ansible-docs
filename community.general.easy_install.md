> MODULE [1mcommunity.general.easy_install[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/easy_install.py)

  Installs Python libraries, optionally in a `virtualenv'.

[1mOPTIONS[0m (red indicates it is required):

   executable  The explicit executable or a pathname to the executable
               to be used to run easy_install for a specific version
               of Python installed in the system. For example
               `easy_install-3.3', if there are both Python 2.7 and
               3.3 installations in the system and you want to run
               easy_install for the Python 3.3 installation.
        default: easy_install
        type: str

   [1mname[0m    A Python library name.
        type: str

   state   The desired state of the library. `latest' ensures that the
           latest version is installed.
        choices: [present, latest]
        default: present
        type: str

   virtualenv  An optional `virtualenv' directory path to install
               into. If the `virtualenv' does not exist, it is created
               automatically.
        default: null
        type: str

   virtualenv_command  The command to create the virtual environment
                       with. For example `pyvenv', `virtualenv',
                       `virtualenv2'.
        default: virtualenv
        type: str

   virtualenv_site_packages  Whether the virtual environment will
                             inherit packages from the global
                             site-packages directory. Note that if
                             this setting is changed on an already
                             existing virtual environment it will not
                             have any effect, the environment must be
                             deleted and newly created.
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

[1mNOTES:[0m
      * Please note that the `easy_install' module can only
        install Python libraries. Thus this module is not able
        to remove libraries. It is generally recommended to use
        the ansible.builtin.pip module which you can first
        install using community.general.easy_install.
      * Also note that `virtualenv' must be installed on the
        remote host if the `virtualenv' parameter is specified.

[1mREQUIREMENTS:[0m  virtualenv


[1mAUTHOR[0m: Matt Wright (@mattupstate)

[1mEXAMPLES:[0m
- name: Install or update pip
  community.general.easy_install:
    name: pip
    state: latest

- name: Install Bottle into the specified virtualenv
  community.general.easy_install:
    name: bottle
    virtualenv: /webapps/myapp/venv

