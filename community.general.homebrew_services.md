> MODULE [1mcommunity.general.homebrew_services[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/homebrew_services.py)

  Manages daemons and services using Homebrew.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    An installed homebrew package whose service is to be
           updated.
        aliases: [formula]
        type: str

   path    A `:' separated list of paths to search for `brew'
           executable. Since a package ([4mformula[0m in homebrew
           parlance) location is prefixed relative to the actual path
           of `brew' command, providing an alternative `brew' path
           enables managing different set of packages in an
           alternative location in the system.
        default: /usr/local/bin:/opt/homebrew/bin:/home/linuxbrew/.linuxbrew/bin
        type: path

   state   State of the package's service.
        choices: [present, absent, restarted]
        default: present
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

[1mREQUIREMENTS:[0m  homebrew must already be installed on the target
        system


[1mAUTHOR[0m: Kit Ham (@kitizz)

[1mEXAMPLES:[0m
- name: Install foo package
  community.general.homebrew:
    name: foo
    state: present

- name: Start the foo service (equivalent to `brew services start foo`)
  community.general.homebrew_services:
    name: foo
    state: present

- name: Restart the foo service (equivalent to `brew services restart foo`)
  community.general.homebrew_services:
    name: foo
    state: restarted

- name: Remove the foo service (equivalent to `brew services stop foo`)
  community.general.homebrew_services:
    name: foo
    service_state: absent

[1mRETURN VALUES:[0m

   pid     If the service is now running, this is the PID of the
           service, otherwise -1.
        returned: success
        sample: 1234
        type: int

   running  Whether the service is running after running this command.
        returned: success
        sample: true
        type: bool

