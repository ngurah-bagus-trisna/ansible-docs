> MODULE [1mcommunity.general.django_manage[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/django_manage.py)

  Manages a Django application using the `manage.py' application
  frontend to `django-admin'. With the `virtualenv' parameter, all
  management commands will be executed by the given `virtualenv'
  installation.

[1mOPTIONS[0m (red indicates it is required):

   ack_venv_creation_deprecation  This option no longer has any effect
                                  since community.general 9.0.0.
                                  It will be removed from
                                  community.general 11.0.0.
        default: null
        type: bool

   apps    A list of space-delimited apps to target. Used by the
           `test' command.
        default: null
        type: str

   cache_table  The name of the table used for database-backed
                caching. Used by the `createcachetable' command.
        default: null
        type: str

   clear   Clear the existing files before trying to copy or link the
           original file.
           Used only with the `collectstatic' command. The `--noinput'
           argument will be added automatically.
        default: false
        type: bool

   [1mcommand[0m  The name of the Django management command to run. The
            commands listed below are built in this module and have
            some basic parameter validation.
            `collectstatic' - Collects the static files into
            `STATIC_ROOT'.
            `createcachetable' - Creates the cache tables for use with
            the database cache backend.
            `flush' - Removes all data from the database.
            `loaddata' - Searches for and loads the contents of the
            named `fixtures' into the database.
            `migrate' - Synchronizes the database state with models
            and migrations.
            `test' - Runs tests for all installed apps.
            Other commands can be entered, but will fail if they are
            unknown to Django. Other commands that may prompt for user
            input should be run with the `--noinput' flag.
            Support for the values `cleanup', `syncdb', `validate' was
            removed in community.general 9.0.0. See note about
            supported versions of Django.
        type: str

   database  The database to target. Used by the `createcachetable',
             `flush', `loaddata', `syncdb', and `migrate' commands.
        default: null
        type: str

   failfast  Fail the command immediately if a test fails. Used by the
             `test' command.
        aliases: [fail_fast]
        default: false
        type: bool

   fixtures  A space-delimited list of fixture file names to load in
             the database. [1mRequired[0m by the `loaddata' command.
        default: null
        type: str

   link    Will create links to the files instead of copying them, you
           can only use this parameter with `collectstatic' command.
        default: null
        type: bool

   merge   Will run out-of-order or missing migrations as they are not
           rollback migrations, you can only use this parameter with
           `migrate' command.
        default: null
        type: bool

   [1mproject_path[0m  The path to the root of the Django application where
                 `manage.py' lives.
        aliases: [app_path, chdir]
        type: path

   pythonpath  A directory to add to the Python path. Typically used
               to include the settings module if it is located
               external to the application directory.
               This would be equivalent to adding `pythonpath''s value
               to the `PYTHONPATH' environment variable.
        aliases: [python_path]
        default: null
        type: path

   settings  The Python path to the application's settings module,
             such as `myapp.settings'.
        default: null
        type: path

   skip    Will skip over out-of-order missing migrations, you can
           only use this parameter with `migrate' command.
        default: null
        type: bool

   testrunner  Controls the test runner class that is used to execute
               tests.
               This parameter is passed as-is to `manage.py'.
        aliases: [test_runner]
        default: null
        type: str

   virtualenv  An optional path to a `virtualenv' installation to use
               while running the manage application.
               The virtual environment must exist, otherwise the
               module will fail.
        aliases: [virtual_env]
        default: null
        type: path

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
      * [1mATTENTION[0m: Support for Django releases older
        than 4.1 has been removed in community.general version
        9.0.0. While the module allows for free-form commands,
        not verifying the version of Django being used, it is
        [1mstrongly recommended[0m to use a more recent
        version of the framework.
      * Please notice that Django 4.1 requires Python 3.8 or
        greater.
      * This module will not create a virtualenv if the
        `virtualenv' parameter is specified and a virtual
        environment does not already exist at the given
        location. This behavior changed in community.general
        version 9.0.0.
      * The recommended way to create a virtual environment in
        Ansible is by using ansible.builtin.pip.
      * This module assumes English error messages for the
        `createcachetable' command to detect table existence,
        unfortunately.
      * To be able to use the `collectstatic' command, you must
        have enabled `staticfiles' in your settings.
      * Your `manage.py' application must be executable
        (`rwxr-xr-x'), and must have a valid shebang, for
        example `#!/usr/bin/env python', for invoking the
        appropriate Python interpreter.

[1mSEE ALSO:[0m
      * django-admin and manage.py Reference
           Reference for `django-admin' or `manage.py' commands.
           https://docs.djangoproject.com/en/4.1/ref/django-admin/
      * Django Download page
           The page showing how to get Django and the timeline
           of supported releases.
           https://www.djangoproject.com/download/
      * What Python version can I use with Django?
           From the Django FAQ, the response to Python
           requirements for the framework.
           https://docs.djangoproject.com/en/dev/faq/install/#what-python-version-can-i-use-with-django

[1mREQUIREMENTS:[0m  django >= 4.1


[1mAUTHOR[0m: Alexei Znamensky (@russoz), Scott Anderson (@tastychutney)

[1mEXAMPLES:[0m
- name: Run cleanup on the application installed in django_dir
  community.general.django_manage:
    command: clearsessions
    project_path: "{{ django_dir }}"

- name: Load the initial_data fixture into the application
  community.general.django_manage:
    command: loaddata
    project_path: "{{ django_dir }}"
    fixtures: "{{ initial_data }}"

- name: Run syncdb on the application
  community.general.django_manage:
    command: migrate
    project_path: "{{ django_dir }}"
    settings: "{{ settings_app_name }}"
    pythonpath: "{{ settings_dir }}"
    virtualenv: "{{ virtualenv_dir }}"

- name: Run the SmokeTest test case from the main app. Useful for testing deploys
  community.general.django_manage:
    command: test
    project_path: "{{ django_dir }}"
    apps: main.SmokeTest

- name: Create an initial superuser
  community.general.django_manage:
    command: "createsuperuser --noinput --username=admin --email=admin@example.com"
    project_path: "{{ django_dir }}"

