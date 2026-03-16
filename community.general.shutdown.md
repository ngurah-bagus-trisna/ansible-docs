> MODULE [1mcommunity.general.shutdown[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/shutdown.py)

  Shut downs a machine.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   delay   Seconds to wait before shutdown. Passed as a parameter to
           the shutdown command.
           On Linux, macOS and OpenBSD, this is converted to minutes
           and rounded down. If less than 60, it is set to 0.
           On Solaris and FreeBSD, this represents seconds.
        default: 0
        type: int

   msg     Message to display to users before shutdown.
        default: Shut down initiated by Ansible
        type: str

   search_paths  Paths to search on the remote machine for the
                 `shutdown' command.
                 [4mOnly[0m these paths are searched for the
                 `shutdown' command. `PATH' is ignored in the remote
                 node when searching for the `shutdown' command.
        default: [/sbin, /usr/sbin, /usr/local/sbin]
        elements: path
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller.
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword.
        support: full

[1mNOTES:[0m
      * `PATH' is ignored on the remote node when searching for
        the `shutdown' command. Use `search_paths' to specify
        locations to search if the default paths do not work.
      * The `msg' and `delay' options are not supported when a
        shutdown command is not found in `search_paths', instead
        the module attempts to shutdown the system by calling
        `systemctl shutdown'.

[1mSEE ALSO:[0m
      * Module ansible.builtin.reboot
           The official documentation on the
           ansible.builtin.reboot module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/reboot_module.html

[1mAUTHOR[0m: Matt Davis (@nitzmahone), Sam Doran (@samdoran), Amin Vakil (@aminvakil)

[1mEXAMPLES:[0m
- name: Unconditionally shut down the machine with all defaults
  community.general.shutdown:

- name: Delay shutting down the remote node
  community.general.shutdown:
    delay: 60

- name: Shut down a machine with shutdown command in unusual place
  community.general.shutdown:
    search_paths:
      - '/lib/molly-guard'

[1mRETURN VALUES:[0m

   shutdown  `true' if the machine has been shut down.
        returned: always
        sample: true
        type: bool

