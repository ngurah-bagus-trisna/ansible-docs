> MODULE [1mcommunity.general.launchd[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/launchd.py)

  Manage launchd services on target macOS hosts.

[1mOPTIONS[0m (red indicates it is required):

   enabled  Whether the service should start on boot.
            [1mAt least one of state and enabled are required[0m.
        default: null
        type: bool

   force_stop  Whether the service should not be restarted
               automatically by launchd.
               Services might have the 'KeepAlive' attribute set to
               true in a launchd configuration. In case this is set to
               true, stopping a service will cause that launchd starts
               the service again.
               Set this option to `true' to let this module change the
               `KeepAlive' attribute to `false'.
        default: false
        type: bool

   [1mname[0m    Name of the service.
        type: str

   plist   Name of the `.plist' file for the service.
           Defaults to `{name}.plist'.
        default: null
        type: str

   state   `started'/`stopped' are idempotent actions that will not
           run commands unless necessary.
           Launchd does not support `restarted' nor `reloaded'
           natively. These will trigger a stop/start (restarted) or an
           unload/load (reloaded).
           `restarted' unloads and loads the service before start to
           ensure that the latest job definition (plist) is used.
           `reloaded' unloads and loads the service to ensure that the
           latest job definition (plist) is used. Whether a service is
           started or stopped depends on the content of the definition
           file.
        choices: [reloaded, restarted, started, stopped, unloaded]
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
      * A user must privileged to manage services using this
        module.

[1mREQUIREMENTS:[0m  A system managed by launchd, The plistlib Python
        library


[1mAUTHOR[0m: Martin Migasiewicz (@martinm82)

[1mEXAMPLES:[0m
- name: Make sure spotify webhelper is started
  community.general.launchd:
    name: com.spotify.webhelper
    state: started

- name: Deploy custom memcached job definition
  template:
    src: org.memcached.plist.j2
    dest: /Library/LaunchDaemons/org.memcached.plist

- name: Run memcached
  community.general.launchd:
    name: org.memcached
    state: started

- name: Stop memcached
  community.general.launchd:
    name: org.memcached
    state: stopped

- name: Stop memcached
  community.general.launchd:
    name: org.memcached
    state: stopped
    force_stop: true

- name: Restart memcached
  community.general.launchd:
    name: org.memcached
    state: restarted

- name: Unload memcached
  community.general.launchd:
    name: org.memcached
    state: unloaded

- name: restart sshd
  community.general.launchd:
    name: com.openssh.sshd
    plist: ssh.plist
    state: restarted

[1mRETURN VALUES:[0m

   status  Metadata about service status.
        returned: always
        sample:
          current_pid: '-'
          current_state: stopped
          previous_pid: '82636'
          previous_state: running
        type: dict

