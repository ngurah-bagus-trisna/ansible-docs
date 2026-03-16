> MODULE [1mcommunity.general.nosh[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nosh.py)

  Control running and enabled state for system-wide or user services.
  BSD and Linux systems are supported.

[1mOPTIONS[0m (red indicates it is required):

   enabled  Enable or disable the service, independently of `*.preset'
            file preference or running state. Mutually exclusive with
            `preset'. Will take effect prior to `state=reset'.
        default: null
        type: bool

   [1mname[0m    Name of the service to manage.
        type: str

   preset  Enable or disable the service according to local
           preferences in `*.preset' files. Mutually exclusive with
           `enabled'. Only has an effect if set to true. Will take
           effect prior to `state=reset'.
        default: null
        type: bool

   state   `started'/`stopped' are idempotent actions that will not
           run commands unless necessary.
           `restarted' will always bounce the service.
           `reloaded' will send a SIGHUP or start the service.
           `reset' will start or stop the service according to whether
           it is enabled or not.
        choices: [started, stopped, reset, restarted, reloaded]
        default: null
        type: str

   user    Run system-control talking to the calling user's service
           manager, rather than the system-wide service manager.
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
      * Information on the nosh utilities suite may be found at
        https://jdebp.eu/Softwares/nosh/.

[1mREQUIREMENTS:[0m  A system with an active nosh service manager, see
        Notes for further information.


[1mAUTHOR[0m: Thomas Caravia (@tacatac)

[1mEXAMPLES:[0m
- name: Start dnscache if not running
  community.general.nosh:
    name: dnscache
    state: started

- name: Stop mpd, if running
  community.general.nosh:
    name: mpd
    state: stopped

- name: Restart unbound or start it if not already running
  community.general.nosh:
    name: unbound
    state: restarted

- name: Reload fail2ban or start it if not already running
  community.general.nosh:
    name: fail2ban
    state: reloaded

- name: Disable nsd
  community.general.nosh:
    name: nsd
    enabled: false

- name: For package installers, set nginx running state according to local enable settings, preset and reset
  community.general.nosh:
    name: nginx
    preset: true
    state: reset

- name: Reboot the host if nosh is the system manager, would need a "wait_for*" task at least, not recommended as-is
  community.general.nosh:
    name: reboot
    state: started

- name: Using conditionals with the module facts
  tasks:
    - name: Obtain information on tinydns service
      community.general.nosh:
        name: tinydns
      register: result

    - name: Fail if service not loaded
      ansible.builtin.fail:
        msg: "The {{ result.name }} service is not loaded"
      when: not result.status

    - name: Fail if service is running
      ansible.builtin.fail:
        msg: "The {{ result.name }} service is running"
      when: result.status and result.status['DaemontoolsEncoreState'] == "running"

[1mRETURN VALUES:[0m

   enabled  Whether the service is enabled at system bootstrap.
        returned: success
        sample: true
        type: bool

   name    Name used to find the service.
        returned: success
        sample: sshd
        type: str

   preset  Whether the enabled status reflects the one set in the
           relevant `*.preset' file.
        returned: success
        sample: 'False'
        type: bool

   service_path  Resolved path for the service.
        returned: success
        sample: /var/sv/sshd
        type: str

   state   Service process run state, `none' if the service is not
           loaded and will not be started.
        returned: if state option is used
        sample: reloaded
        type: str

   status  A dictionary with the key=value pairs returned by
           `system-control show-json' or `none' if the service is not
           loaded.
        returned: success
        type: complex
        contains:

          returned: success
          sample: [/etc/service-bundles/targets/basic, ../sshdgenkeys, log]
          type: list

          returned: success
          sample: [/etc/service-bundles/targets/shutdown]
          type: list

          returned: success
          sample: []
          type: list

          returned: success
          sample: running
          type: str

          returned: success
          sample: up
          type: str

          returned: success
          sample: true
          type: bool

          returned: success
          sample: ../cyclog@sshd
          type: str

          returned: success
          sample: 661
          type: int

          returned: success
          sample: 'False'
          type: bool

          returned: success
          sample: 'False'
          type: bool

          returned: success
          sample: 'False'
          type: bool

          returned: success
          sample: []
          type: list

          returned: success
          sample: '0'
          type: int

          returned: success
          sample: '0'
          type: int

          returned: success
          sample: 4611686019935648081
          type: int

          returned: success
          sample: 1508260140
          type: int

          returned: success
          sample: '0'
          type: int

          returned: success
          sample: '0'
          type: int

          returned: success
          sample: 4611686019935648081
          type: int

          returned: success
          sample: 1508260140
          type: int

          returned: success
          sample: 1
          type: int

          returned: success
          sample: '0'
          type: int

          returned: success
          sample: 4611686019935648081
          type: int

          returned: success
          sample: 1508260140
          type: int

          returned: success
          sample: '0'
          type: int

          returned: success
          sample: '0'
          type: int

          returned: success
          sample: 4611686019935648081
          type: int

          returned: success
          sample: 1508260140
          type: int

          returned: success
          sample: [/etc/service-bundles/targets/shutdown]
          type: list

          returned: success
          sample: 4611686019935648081
          type: int

          returned: success
          sample: 1508260140
          type: int

          returned: success
          sample: nothing
          type: str

          returned: success
          sample: [/etc/service-bundles/targets/server, /etc/service-bundles/targets/sockets]
          type: list

          returned: success
          sample: [/etc/service-bundles/targets/basic, ../sshdgenkeys]
          type: list

   user    Whether the user-level service manager is called.
        returned: success
        sample: false
        type: bool

