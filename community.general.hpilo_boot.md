> MODULE [1mcommunity.general.hpilo_boot[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hpilo_boot.py)

  This module boots a system through its HP iLO interface. The boot
  media can be one of: `cdrom', `floppy', `hdd', `network', or `usb'.
  This module requires the hpilo python module.

[1mOPTIONS[0m (red indicates it is required):

   force   Whether to force a reboot (even when the system is already
           booted).
           As a safeguard, without force, hpilo_boot will refuse to
           reboot a server that is already running.
        default: false
        type: bool

   [1mhost[0m    The HP iLO hostname/address that is linked to the physical
           system.
        type: str

   image   The URL of a cdrom, floppy or usb boot media image in the
           form `protocol://username:password@hostname:port/filename'.
           `protocol' is either `http' or `https'.
           `username:password' is optional.
           `port' is optional.
        default: null
        type: str

   login   The login name to authenticate to the HP iLO interface.
        default: Administrator
        type: str

   media   The boot media to boot the system from.
        choices: [cdrom, floppy, rbsu, hdd, network, normal, usb]
        default: null
        type: str

   password  The password to authenticate to the HP iLO interface.
        default: admin
        type: str

   ssl_version  Change the ssl_version used.
        choices: [SSLv3, SSLv23, TLSv1, TLSv1_1, TLSv1_2]
        default: TLSv1
        type: str

   state   The state of the boot media.
           `no_boot': Do not boot from the device.
           `boot_once': Boot from the device once and then
           notthereafter.
           `boot_always': Boot from the device each time the server is
           rebooted.
           `connect': Connect the virtual media device and set to
           boot_always.
           `disconnect': Disconnects the virtual media device and set
           to no_boot.
           `poweroff': Power off the server.
        choices: [boot_always, boot_once, connect, disconnect, no_boot, poweroff]
        default: boot_once
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * To use a USB key image you need to specify floppy as
        boot media.
      * This module ought to be run from a system that can
        access the HP iLO interface directly, either by using
        `local_action' or using `delegate_to'.

[1mREQUIREMENTS:[0m  python-hpilo


[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Task to boot a system using an ISO from an HP iLO interface only if the system is an HP server
  community.general.hpilo_boot:
    host: YOUR_ILO_ADDRESS
    login: YOUR_ILO_LOGIN
    password: YOUR_ILO_PASSWORD
    media: cdrom
    image: http://some-web-server/iso/boot.iso
  when: cmdb_hwmodel.startswith('HP ')
  delegate_to: localhost

- name: Power off a server
  community.general.hpilo_boot:
    host: YOUR_ILO_HOST
    login: YOUR_ILO_LOGIN
    password: YOUR_ILO_PASSWORD
    state: poweroff
  delegate_to: localhost

