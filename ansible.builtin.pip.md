> MODULE [1mansible.builtin.pip[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/pip.py)

  Manage Python library dependencies. To use this module, one of the
  following keys is required: `name' or `requirements'.

[1mOPTIONS[0m (red indicates it is required):

   break_system_packages  Allow `pip' to modify an externally-managed
                          Python installation as defined by PEP 668.
                          This is typically required when installing
                          packages outside a virtual environment on
                          modern systems.
        default: false
        type: bool

   chdir   cd into this directory before running the command.
        default: null
        type: path

   editable  Pass the editable flag.
        default: 'no'
        type: bool

   executable  The explicit executable or pathname for the `pip'
               executable, if different from the Ansible Python
               interpreter. For example `pip3.13', if there are
               multiple Python installations in the system and you
               want to run pip for the Python 3.13 installation.
               Mutually exclusive with `virtualenv' (added in 2.1).
               Does not affect the Ansible Python interpreter.
               The `setuptools' package must be installed for both the
               Ansible Python interpreter and for the version of
               Python specified by this option.
        default: null
        type: path

   extra_args  Extra arguments passed to `pip'.
        default: null
        type: str

   name    The name of a Python library to install or the
           url(bzr+,hg+,git+,svn+) of the remote package.
           This can be a list (since 2.2) and contain version
           specifiers (since 2.7).
        default: null
        elements: str
        type: list

   requirements  The path to a pip requirements file, which should be
                 local to the remote system. File can be specified as
                 a relative path if using the `chdir' option.
        default: null
        type: str

   state   The state of module.
           The `forcereinstall' option is only available in Ansible
           2.1 and above.
        choices: [absent, forcereinstall, latest, present]
        default: present
        type: str

   umask   The system umask to apply before installing the pip
           package. This is useful, for example, when installing on
           systems that have a very restrictive umask by default
           (e.g., `0077') and you want to `pip install' packages which
           are to be used by all users. Note that this requires you to
           specify desired umask mode as an octal string, (e.g.,
           `0022').
        default: null
        type: str

   version  The version number to install of the Python library
            specified in the `name' parameter.
        default: null
        type: str

   virtualenv  An optional path to a [4mvirtualenv[0m directory to
               install into. It cannot be specified together with the
               `executable' parameter (added in 2.1). If the
               virtualenv does not exist, it will be created before
               installing packages. The optional
               `virtualenv_site_packages', `virtualenv_command', and
               `virtualenv_python' options affect the creation of the
               virtualenv.
        default: null
        type: path

   virtualenv_command  The command or a pathname to the command to
                       create the virtual environment with. For
                       example `pyvenv', `virtualenv', `virtualenv2',
                       `~/bin/virtualenv',
                       `/usr/local/bin/virtualenv'.
        default: virtualenv
        type: path

   virtualenv_python  The Python executable used for creating the
                      virtual environment. For example `python3.13'.
                      When not specified, the Python version used to
                      run the ansible module is used. This parameter
                      should not be used when `virtualenv_command' is
                      using `pyvenv' or the `-m venv' module.
        default: null
        type: str

   virtualenv_site_packages  Whether the virtual environment will
                             inherit packages from the global
                             `site-packages' directory. Note that if
                             this setting is changed on an already
                             existing virtual environment it will not
                             have any effect, the environment must be
                             deleted and newly created.
        default: 'no'
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * Python installations marked externally-managed (as
        defined by PEP668) cannot be updated by pip versions >=
        23.0.1 without the use of a virtual environment or
        setting the `break_system_packages' option.
      * The virtualenv (http://www.virtualenv.org/) must be
        installed on the remote host if the virtualenv parameter
        is specified and the virtualenv needs to be created.
      * Although it executes using the Ansible Python
        interpreter, the pip module shells out to run the actual
        pip command, so it can use any pip version you specify
        with `executable'. By default, it uses the pip version
        for the Ansible Python interpreter.
      * The interpreter used by Ansible (see
        ansible_python_interpreter) requires the setuptools
        package, regardless of the version of pip set with the
        `executable' option.

[1mREQUIREMENTS:[0m  pip, virtualenv, setuptools or packaging


[1mAUTHOR[0m: Matt Wright (@mattupstate)

[1mEXAMPLES:[0m
- name: Install bottle python package
  ansible.builtin.pip:
    name: bottle

- name: Install bottle python package on version 0.11
  ansible.builtin.pip:
    name: bottle==0.11

- name: Install bottle python package with version specifiers
  ansible.builtin.pip:
    name: bottle>0.10,<0.20,!=0.11

- name: Install multi python packages with version specifiers
  ansible.builtin.pip:
    name:
      - django>1.11.0,<1.12.0
      - bottle>0.10,<0.20,!=0.11

- name: Install python package using a proxy
  ansible.builtin.pip:
    name: six
  environment:
    http_proxy: 'http://127.0.0.1:8080'
    https_proxy: 'https://127.0.0.1:8080'

# You do not have to supply '-e' option in extra_args
- name: Install MyApp using one of the remote protocols (bzr+,hg+,git+,svn+)
  ansible.builtin.pip:
    name: svn+http://myrepo/svn/MyApp#egg=MyApp

- name: Install MyApp using one of the remote protocols (bzr+,hg+,git+)
  ansible.builtin.pip:
    name: git+http://myrepo/app/MyApp

- name: Install MyApp from local tarball
  ansible.builtin.pip:
    name: file:///path/to/MyApp.tar.gz

- name: Install bottle into the specified (virtualenv), inheriting none of the globally installed modules
  ansible.builtin.pip:
    name: bottle
    virtualenv: /my_app/venv

- name: Install bottle into the specified (virtualenv), inheriting globally installed modules
  ansible.builtin.pip:
    name: bottle
    virtualenv: /my_app/venv
    virtualenv_site_packages: yes

- name: Install bottle into the specified (virtualenv), using Python 3.13
  ansible.builtin.pip:
    name: bottle
    virtualenv: /my_app/venv
    virtualenv_command: virtualenv-3.13

- name: Install bottle within a user home directory
  ansible.builtin.pip:
    name: bottle
    extra_args: --user

- name: Install specified python requirements
  ansible.builtin.pip:
    requirements: /my_app/requirements.txt

- name: Install specified python requirements in indicated (virtualenv)
  ansible.builtin.pip:
    requirements: /my_app/requirements.txt
    virtualenv: /my_app/venv

- name: Install specified python requirements and custom Index URL
  ansible.builtin.pip:
    requirements: /my_app/requirements.txt
    extra_args: -i https://example.com/pypi/simple

- name: Install specified python requirements offline from a local directory with downloaded packages
  ansible.builtin.pip:
    requirements: /my_app/requirements.txt
    extra_args: "--no-index --find-links=file:///my_downloaded_packages_dir"

- name: Install bottle for Python 3.13 specifically, using the 'pip3.13' executable
  ansible.builtin.pip:
    name: bottle
    executable: pip3.13

- name: Install bottle, forcing reinstallation if it's already installed
  ansible.builtin.pip:
    name: bottle
    state: forcereinstall

- name: Install bottle while ensuring the umask is 0022 (to ensure other users can use it)
  ansible.builtin.pip:
    name: bottle
    umask: "0022"
  become: True

- name: Run a module inside a virtual environment
  block:
    - name: Ensure the virtual environment exists
      pip:
        name: psutil
        virtualenv: "{{ venv_dir }}"
        # On Debian-based systems the correct python*-venv package must be installed to use the `venv` module.
        virtualenv_command: "{{ ansible_python_interpreter }} -m venv"

    - name: Run a module inside the virtual environment
      wait_for:
        port: 22
      vars:
        # Alternatively, use a block to affect multiple tasks, or use set_fact to affect the remainder of the playbook.
        ansible_python_interpreter: "{{ venv_python }}"

  vars:
    venv_dir: /tmp/pick-a-better-venv-path
    venv_python: "{{ venv_dir }}/bin/python"

[1mRETURN VALUES:[0m

   cmd     pip command used by the module
        returned: success
        sample: pip2 install ansible six
        type: str

   name    list of python modules targeted by pip
        returned: success
        sample: [ansible, six]
        type: list

   requirements  Path to the requirements file
        returned: success, if a requirements file was provided
        sample: /srv/git/project/requirements.txt
        type: str

   version  Version of the package specified in 'name'
        returned: success, if a name and version were provided
        sample: 2.5.1
        type: str

   virtualenv  Path to the virtualenv
        returned: success, if a virtualenv path was provided
        sample: /tmp/virtualenv
        type: str

