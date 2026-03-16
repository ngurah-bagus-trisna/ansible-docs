> MODULE [1mcommunity.general.usb_facts[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/usb_facts.py)

  Allows retrieving information about available USB devices through
  `lsusb'.

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts.
        support: full

[1mREQUIREMENTS:[0m  lsusb binary on PATH (usually installed through the
        package usbutils and preinstalled on many
        systems)


[1mAUTHOR[0m: Max Maxopoly (@maxopoly)

[1mEXAMPLES:[0m
- name: Get information about USB devices
  community.general.usb_facts:

- name: Print information about USB devices
  ansible.builtin.debug:
    msg: "On bus {{ item.bus }} device {{ item.device }} with id {{ item.id }} is {{ item.name }}"
  loop: "{{ ansible_facts.usb_devices }}"

[1mRETURN VALUES:[0m

   ansible_facts  Dictionary containing details of connected USB
                  devices.
        returned: always
        type: dict
        contains:

           usb_devices  A list of USB devices available.
          elements: dict
          returned: always
          type: list
          contains:

             bus  The bus the usb device is connected to.
            returned: always
            sample: '001'
            type: str

             device  The device number occupied on the bus.
            returned: always
            sample: '002'
            type: str

             id  ID of the USB device.
            returned: always
            sample: 1d6b:0002
            type: str

             name  Human readable name of the device.
            returned: always
            sample: Linux Foundation 2.0 root hub
            type: str

