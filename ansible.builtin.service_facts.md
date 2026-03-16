> MODULE [1mansible.builtin.service_facts[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/service_facts.py)

  Return service state information as fact data for various service
  management utilities.

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * When accessing the `ansible_facts.services' facts
        collected by this module, it is recommended to not use
        "dot notation" because services can have a `-' character
        in their name which would result in invalid "dot
        notation", such as
        `ansible_facts.services.zuul-gateway'. It is instead
        recommended to using the string value of the service
        name as the key in order to obtain the fact data value
        like `ansible_facts.services['zuul-gateway']'
      * AIX SRC was added in version 2.11.

[1mREQUIREMENTS:[0m  Any of the following supported init systems:
        systemd, sysv, upstart, openrc, AIX SRC


[1mAUTHOR[0m: Adam Miller (@maxamillion)

[1mEXAMPLES:[0m
- name: Populate service facts
  ansible.builtin.service_facts:

- name: Print service facts
  ansible.builtin.debug:
    var: ansible_facts.services

- name: show names of existing systemd services, sometimes systemd knows about services that were never installed
  debug: msg={{ existing_systemd_services | map(attribute='name') }}
  vars:
     known_systemd_services: "{{ ansible_facts['services'].values() | selectattr('source', 'equalto', 'systemd') }}"
     existing_systemd_services: "{{ known_systemd_services | rejectattr('status', 'equalto', 'not-found') }}"

- name: restart systemd service if it exists
  service:
    state: restarted
    name: ntpd.service
  when: ansible_facts['services']['ntpd.service']['status'] | default('not-found') != 'not-found'

[1mRETURN VALUES:[0m

   ansible_facts  Facts to add to ansible_facts about the services on
                  the system
        returned: always
        type: complex
        contains:

           services  States of the services with service name as key.
          elements: dict
          returned: always
          type: list
          contains:

             name  Name of the service.
            returned: always
            sample: arp-ethers.service
            type: str

             source  Init system of the service.
                     One of `rcctl', `systemd', `sysv', `upstart',
                     `src'.
            returned: always
            sample: sysv
            type: str

             state  State of the service.
                    This commonly includes (but is not limited to) the
                    following: `failed', `running', `stopped' or
                    `unknown'.
                    Depending on the used init system additional
                    states might be returned.
            returned: always
            sample: running
            type: str

             status  State of the service.
                     Either `enabled', `disabled', `static',
                     `indirect' or `unknown'.
            returned: systemd systems or RedHat/SUSE flavored sysvinit/upstart or OpenBSD
            sample: enabled
            type: str

