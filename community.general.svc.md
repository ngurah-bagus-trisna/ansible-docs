> MODULE [1mcommunity.general.svc[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/svc.py)

  Controls `daemontools' services on remote hosts using the `svc'
  utility.

[1mOPTIONS[0m (red indicates it is required):

   downed  Should a `down' file exist or not, if it exists it disables
           auto startup. Defaults to `false'. Downed does not imply
           stopped.
        default: null
        type: bool

   enabled  Whether the service is enabled or not, if disabled it also
            implies `state=stopped'. Take note that a service can be
            enabled and downed (no auto restart).
        default: null
        type: bool

   [1mname[0m    Name of the service to manage.
        type: str

   service_dir  Directory `svscan' watches for services.
        default: /service
        type: str

   service_src  Directory where services are defined, the source of
                symlinks to `service_dir'.
        default: /etc/service
        type: str

   state   `started'/`stopped' are idempotent actions that will not
           run commands unless necessary.
           `restarted' will always bounce the svc (svc -t) and
           `killed' will always bounce the svc (svc -k).
           `reloaded' will send a sigusr1 (svc -1).
           `once' will run a normally downed svc once (svc -o), not
           really an idempotent operation.
        choices: [killed, once, reloaded, restarted, started, stopped]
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

[1mAUTHOR[0m: Brian Coca (@bcoca)

[1mEXAMPLES:[0m
- name: Start svc dnscache, if not running
  community.general.svc:
    name: dnscache
    state: started

- name: Stop svc dnscache, if running
  community.general.svc:
    name: dnscache
    state: stopped

- name: Kill svc dnscache, in all cases
  community.general.svc:
    name: dnscache
    state: killed

- name: Restart svc dnscache, in all cases
  community.general.svc:
    name: dnscache
    state: restarted

- name: Reload svc dnscache, in all cases
  community.general.svc:
    name: dnscache
    state: reloaded

- name: Using alternative svc directory location
  community.general.svc:
    name: dnscache
    state: reloaded
    service_dir: /var/service

