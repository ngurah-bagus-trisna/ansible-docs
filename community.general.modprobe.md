> MODULE [1mcommunity.general.modprobe[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/modprobe.py)

  Load or unload kernel modules.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Name of kernel module to manage.
        type: str

   params  Modules parameters.
        default: ''
        type: str

   persistent  Persistency between reboots for configured module.
               This option creates files in `/etc/modules-load.d/' and
               `/etc/modprobe.d/' that make your module configuration
               persistent during reboots.
               If `present', adds module name to
               `/etc/modules-load.d/' and params to `/etc/modprobe.d/'
               so the module will be loaded on next reboot.
               If `absent', will comment out module name from
               `/etc/modules-load.d/' and comment out params from
               `/etc/modprobe.d/' so the module will not be loaded on
               next reboot.
               If `disabled', will not touch anything and leave
               `/etc/modules-load.d/' and `/etc/modprobe.d/' as it is.
               Note that it is usually a better idea to rely on the
               automatic module loading by PCI IDs, USB IDs, DMI IDs
               or similar triggers encoded in the kernel modules
               themselves instead of configuration like this.
               In fact, most modern kernel modules are prepared for
               automatic loading already.
               [1mNote:[0m This option works only with distributions
               that use `systemd' when set to values other than
               `disabled'.
        choices: [disabled, absent, present]
        default: disabled
        type: str

   state   Whether the module should be present or absent.
        choices: [absent, present]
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

[1mAUTHOR[0m: David Stygstra (@stygstra), Julien Dauphant (@jdauphant), Matt Jeffery (@mattjeffery)

[1mEXAMPLES:[0m
- name: Add the 802.1q module
  community.general.modprobe:
    name: 8021q
    state: present

- name: Add the dummy module
  community.general.modprobe:
    name: dummy
    state: present
    params: 'numdummies=2'

- name: Add the dummy module and make sure it is loaded after reboots
  community.general.modprobe:
    name: dummy
    state: present
    params: 'numdummies=2'
    persistent: present

