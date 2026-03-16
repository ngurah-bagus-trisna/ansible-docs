> MODULE [1mcommunity.general.gunicorn[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/gunicorn.py)

  Starts gunicorn with the parameters specified. Common settings for
  gunicorn configuration are supported. For additional configuration
  use a config file See
  https://gunicorn-docs.readthedocs.io/en/latest/settings.html for
  more options. It's recommended to always use the chdir option to
  avoid problems with the location of the app.

[1mOPTIONS[0m (red indicates it is required):

   [1mapp[0m     The app module. A name refers to a WSGI callable that
           should be found in the specified module.
        aliases: [name]
        type: str

   chdir   Chdir to specified directory before apps loading.
        default: null
        type: path

   config  Path to the gunicorn configuration file.
        aliases: [conf]
        default: null
        type: path

   pid     A filename to use for the PID file. If not set and not
           found on the configuration file a tmp pid file will be
           created to check a successful run of gunicorn.
        default: null
        type: path

   user    Switch worker processes to run as this user.
        default: null
        type: str

   venv    Path to the virtualenv directory.
        aliases: [virtualenv]
        default: null
        type: path

   worker  The type of workers to use. The default class (sync) should
           handle most "normal" types of workloads.
        choices: [sync, eventlet, gevent, 'tornado ', gthread, gaiohttp]
        default: null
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
      * If not specified on config file, a temporary error log
        will be created on /tmp dir. Please make sure you have
        write access in /tmp dir. Not needed but will help you
        to identify any problem with configuration.

[1mREQUIREMENTS:[0m  gunicorn


[1mAUTHOR[0m: Alejandro Gomez (@agmezr)

[1mEXAMPLES:[0m
- name: Simple gunicorn run example
  community.general.gunicorn:
    app: 'wsgi'
    chdir: '/workspace/example'

- name: Run gunicorn on a virtualenv
  community.general.gunicorn:
    app: 'wsgi'
    chdir: '/workspace/example'
    venv: '/workspace/example/venv'

- name: Run gunicorn with a config file
  community.general.gunicorn:
    app: 'wsgi'
    chdir: '/workspace/example'
    conf: '/workspace/example/gunicorn.cfg'

- name: Run gunicorn as ansible user with specified pid and config file
  community.general.gunicorn:
    app: 'wsgi'
    chdir: '/workspace/example'
    conf: '/workspace/example/gunicorn.cfg'
    venv: '/workspace/example/venv'
    pid: '/workspace/example/gunicorn.pid'
    user: 'ansible'

[1mRETURN VALUES:[0m

   gunicorn  Process ID of gunicorn.
        returned: changed
        sample: '1234'
        type: str

