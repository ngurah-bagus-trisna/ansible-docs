> MODULE [1mcommunity.general.django_check[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/django_check.py)

  This module is a wrapper for the execution of `django-admin check'.

[1mOPTIONS[0m (red indicates it is required):

   apps    Restrict checks to specific applications.
           Default is to check all applications.
        default: null
        elements: str
        type: list

   database  Specify databases to run checks against.
             If not specified, Django will not run database tests.
        default: null
        elements: str
        type: list

   deploy  Include additional checks relevant in a deployment setting.
        default: false
        type: bool

   fail_level  Message level that will trigger failure.
               Default is the Django default value. Check the
               documentation for the version being used.
        choices: [CRITICAL, ERROR, WARNING, INFO, DEBUG]
        default: null
        type: str

   pythonpath  Adds the given filesystem path to the Python import
               search path.
               The value will be passed as is to the `--pythonpath'
               argument in `django-admin'.
        default: null
        type: path

   [1msettings[0m  Specifies the settings module to use.
             The value will be passed as is to the `--settings'
             argument in `django-admin'.
        type: str

   skip_checks  Skips running system checks prior to running the
                command.
        default: null
        type: bool

   tags    Restrict checks to specific tags.
        default: null
        elements: str
        type: list

   traceback  Provides a full stack trace in the output when a
              `CommandError' is raised.
        default: null
        type: bool

   venv    Use the the Python interpreter from this virtual
           environment.
           Pass the path to the root of the virtualenv, not the `bin/'
           directory nor the `python' executable.
        default: null
        type: path

   verbosity  Specifies the amount of notification and debug
              information in the output of `django-admin'.
        choices: [0, 1, 2, 3]
        default: null
        type: int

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
      * The outcome of the module is found in the common return
        values `stdout', `stderr', `rc'.
      * The module will fail if `rc' is not zero.
      * The `django-admin' command is always executed using the
        `C' locale, and the option `--no-color' is always
        passed.

[1mSEE ALSO:[0m
      * django-admin and manage.py in official Django
        documentation
           Refer to this documentation for the builtin commands
           and options of `django-admin'. Please make sure that
           you select the right version of Django in the version
           selector on that page.
           https://docs.djangoproject.com/en/5.0/ref/django-admin/

[1mAUTHOR[0m: Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: Check the entire project
  community.general.django_check:
    settings: myproject.settings

- name: Create the project using specific databases
  community.general.django_check:
    database:
      - somedb
      - myotherdb
    settings: fancysite.settings
    pythonpath: /home/joedoe/project/fancysite
    venv: /home/joedoe/project/fancysite/venv

[1mRETURN VALUES:[0m

   run_info  Command-line execution information.
        returned: success and `verbosity' >= 3
        type: dict

   version  Version of Django.
        returned: always
        sample: 5.1.2
        type: str

