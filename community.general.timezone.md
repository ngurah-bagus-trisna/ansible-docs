> MODULE [1mcommunity.general.timezone[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/timezone.py)

  This module configures the timezone setting, both of the system
  clock and of the hardware clock. If you want to set up the NTP, use
  ansible.builtin.service module.
  It is recommended to restart `crond' after changing the timezone,
  otherwise the jobs may run at the wrong time.
  Several different tools are used depending on the OS/Distribution
  involved. For Linux it can use `timedatectl' or edit
  `/etc/sysconfig/clock' or `/etc/timezone' and `hwclock'. On SmartOS,
  `sm-set-timezone', for macOS, `systemsetup', for BSD,
  `/etc/localtime' is modified. On AIX, `chtz' is used.
  Make sure that the zoneinfo files are installed with the appropriate
  OS package, like `tzdata' (usually always installed, when not using
  a minimal installation like Alpine Linux).
  Windows and HPUX are not supported, please let us know if you find
  any other OS/distro in which this fails.

[1mOPTIONS[0m (red indicates it is required):

   hwclock  Whether the hardware clock is in UTC or in local timezone.
            Default is to keep current setting.
            Note that this option is recommended not to change and may
            fail to configure, especially on virtual environments such
            as AWS.
            [1mAt least one[0m of `name' and `hwclock' are required.
            [4mOnly used on Linux[0m.
        aliases: [rtc]
        choices: [local, UTC]
        default: null
        type: str

   name    Name of the timezone for the system clock.
           Default is to keep current setting.
           [1mAt least one[0m of `name' and `hwclock' are required.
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
        support: full

[1mNOTES:[0m
      * On Ubuntu 24.04 the `util-linux-extra' package is
        required to provide the `hwclock' command.
      * On SmartOS the `sm-set-timezone' utility (part of the
        smtools package) is required to set the zone timezone.
      * On AIX only Olson/tz database timezones are usable
        (POSIX is not supported). An OS reboot is also required
        on AIX for the new timezone setting to take effect. Note
        that AIX 6.1+ is needed (OS level 61 or newer).

[1mAUTHOR[0m: Shinichi TAMURA (@tmshn), Jasper Lievisse Adriaanse (@jasperla), Indrajit Raychaudhuri (@indrajitr)

[1mEXAMPLES:[0m
- name: Set timezone to Asia/Tokyo
  become: true
  community.general.timezone:
    name: Asia/Tokyo

[1mRETURN VALUES:[0m

   diff    The differences about the given arguments.
        returned: success
        type: complex
        contains:

           after  The values after change.
          type: dict

           before  The values before change.
          type: dict

