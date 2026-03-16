> MODULE [1mcommunity.general.say[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/say.py)

  Makes a computer speak! Amuse your friends, annoy your coworkers!

[1mOPTIONS[0m (red indicates it is required):

   [1mmsg[0m     What to say.
        type: str

   voice   What voice to use.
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
        support: none

[1mNOTES:[0m
      * In 2.5, this module has been renamed from `osx_say' to
        community.general.say.
      * If you like this module, you may also be interested in
        the osx_say callback plugin.
      * A list of available voices, with language, can be found
        by running `say -v ?' on a OSX host and `espeak
        --voices' on a Linux host.

[1mREQUIREMENTS:[0m  say or espeak or espeak-ng


[1mAUTHOR[0m: Ansible Core Team, Michael DeHaan (@mpdehaan)

[1mEXAMPLES:[0m
- name: Makes a computer to speak
  community.general.say:
    msg: '{{ inventory_hostname }} is all done'
    voice: Zarvox
  delegate_to: localhost

