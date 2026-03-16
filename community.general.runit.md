> MODULE [1mcommunity.general.runit[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/runit.py)

  Controls runit services on remote hosts using the sv utility.

[1mOPTIONS[0m (red indicates it is required):

   enabled  Whether the service is enabled or not, if disabled it also
            implies stopped.
        default: null
        type: bool

   [1mname[0m    Name of the service to manage.
        type: str

   service_dir  Directory runsv watches for services.
        default: /var/service
        type: str

   service_src  Directory where services are defined, the source of
                symlinks to `service_dir'.
        default: /etc/sv
        type: str

   state   `started'/`stopped' are idempotent actions that will not
           run commands unless necessary. `restarted' will always
           bounce the service (sv restart) and `killed' will always
           bounce the service (sv force-stop). `reloaded' will send a
           HUP (sv reload). `once' will run a normally downed sv once
           (sv once), not really an idempotent operation.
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

[1mAUTHOR[0m: James Sumners (@jsumners)

[1mEXAMPLES:[0m
- name: Start sv dnscache, if not running
  community.general.runit:
    name: dnscache
    state: started

- name: Stop sv dnscache, if running
  community.general.runit:
    name: dnscache
    state: stopped

- name: Kill sv dnscache, in all cases
  community.general.runit:
    name: dnscache
    state: killed

- name: Restart sv dnscache, in all cases
  community.general.runit:
    name: dnscache
    state: restarted

- name: Reload sv dnscache, in all cases
  community.general.runit:
    name: dnscache
    state: reloaded

- name: Use alternative sv directory location
  community.general.runit:
    name: dnscache
    state: reloaded
    service_dir: /run/service

