> MODULE [1mcommunity.general.wakeonlan[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/wakeonlan.py)

  The `wakeonlan' module sends magic Wake-on-LAN (WoL) broadcast
  packets.

[1mOPTIONS[0m (red indicates it is required):

   broadcast  Network broadcast address to use for broadcasting magic
              Wake-on-LAN packet.
        default: 255.255.255.255
        type: str

   [1mmac[0m     MAC address to send Wake-on-LAN broadcast packet for.
        type: str

   port    UDP port to use for magic Wake-on-LAN packet.
        default: 7
        type: int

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
      * This module sends a magic packet, without knowing
        whether it worked.
      * Only works if the target system was properly configured
        for Wake-on-LAN (in the BIOS and/or the OS).
      * Some BIOSes have a different (configurable) Wake-on-LAN
        boot order (in other words, PXE first).

[1mSEE ALSO:[0m
      * Module community.windows.win_wakeonlan

[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mTODO[0m: Add arping support to check whether the system is up (before and after), Enable check-mode support (when we have arping support), Does not have SecureOn password support

[1mEXAMPLES:[0m
- name: Send a magic Wake-on-LAN packet to 00:00:5E:00:53:66
  community.general.wakeonlan:
    mac: '00:00:5E:00:53:66'
    broadcast: 192.0.2.23
  delegate_to: localhost

- community.general.wakeonlan:
    mac: 00:00:5E:00:53:66
    port: 9
  delegate_to: localhost

