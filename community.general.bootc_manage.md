> MODULE [1mcommunity.general.bootc_manage[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/bootc_manage.py)

  This module manages the switching and upgrading of `bootc'.

[1mOPTIONS[0m (red indicates it is required):

   image   The image to switch to.
           This is required when `state=switch'.
        default: null
        type: str

   [1mstate[0m   Control whether to apply the latest image or switch the
           image.
           [1mNote:[0m This will not reboot the system.
           Please use ansible.builtin.reboot to reboot the system.
        choices: [switch, latest]
        type: str

[1mAUTHOR[0m: Ryan Cook (@cooktheryan)

[1mEXAMPLES:[0m
# Switch to a different image
- name: Provide image to switch to a different image and retain the current running image
  community.general.bootc_manage:
    state: switch
    image: "example.com/image:latest"

# Apply updates of the current running image
- name: Apply updates of the current running image
  community.general.bootc_manage:
    state: latest

