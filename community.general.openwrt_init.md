> MODULE [1mcommunity.general.openwrt_init[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/openwrt_init.py)

  Controls OpenWrt services on remote hosts.

[1mOPTIONS[0m (red indicates it is required):

   enabled  Whether the service should start on boot. [1mAt least one
            of state and enabled are required[0m.
        default: null
        type: bool

   [1mname[0m    Name of the service.
        aliases: [service]
        type: str

   pattern  If the service does not respond to the 'running' command,
            name a substring to look for as would be found in the
            output of the `ps' command as a stand-in for a 'running'
            result. If the string is found, the service will be
            assumed to be running.
        default: null
        type: str

   state   `started'/`stopped' are idempotent actions that will not
           run commands unless necessary.
           `restarted' will always bounce the service.
           `reloaded' will always reload.
        choices: [started, stopped, restarted, reloaded]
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

[1mNOTES:[0m
      * One option other than `name' is required.

[1mREQUIREMENTS:[0m  An OpenWrt system (with python)


[1mAUTHOR[0m: Andrew Gaffney (@agaffney)

[1mEXAMPLES:[0m
- name: Start service httpd, if not running
  community.general.openwrt_init:
    state: started
    name: httpd

- name: Stop service cron, if running
  community.general.openwrt_init:
    name: cron
    state: stopped

- name: Reload service httpd, in all cases
  community.general.openwrt_init:
    name: httpd
    state: reloaded

- name: Enable service httpd
  community.general.openwrt_init:
    name: httpd
    enabled: true

