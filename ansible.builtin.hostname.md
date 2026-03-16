> MODULE [1mansible.builtin.hostname[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/hostname.py)

  Set system's hostname. Supports most OSs/Distributions including
  those using `systemd'.
  Windows, HP-UX, and AIX are not currently supported.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Name of the host.
           If the value is a fully qualified domain name that does not
           resolve from the given host, this will cause the module to
           hang for a few seconds while waiting for the name
           resolution attempt to timeout.
        type: str

   use     Which strategy to use to update the hostname.
           If not set we try to autodetect, but this can be
           problematic, particularly with containers as they can
           present misleading information.
           Note that `systemd' should be specified for RHEL/EL/CentOS
           7+. Older distributions should use `redhat'.
        choices: [alpine, debian, freebsd, generic, macos, macosx, darwin, openbsd, openrc, redhat,
          sles, solaris, systemd]
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * This module does [1mNOT[0m modify `/etc/hosts'. You
        need to modify it yourself using other modules such as
        ansible.builtin.template or ansible.builtin.replace.
      * On macOS, this module uses `scutil' to set `HostName',
        `ComputerName', and `LocalHostName'. Since
        `LocalHostName' cannot contain spaces or most special
        characters, this module will replace characters when
        setting `LocalHostName'.

[1mREQUIREMENTS:[0m  hostname


[1mAUTHOR[0m: Adrian Likins (@alikins), Hideki Saito (@saito-hideki)

[1mEXAMPLES:[0m
- name: Set a hostname
  ansible.builtin.hostname:
    name: web01

- name: Set a hostname specifying strategy
  ansible.builtin.hostname:
    name: web01
    use: systemd

