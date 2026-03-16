> MODULE [1mcommunity.general.aix_inittab[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/aix_inittab.py)

  Manages the `inittab' on AIX.

[1mOPTIONS[0m (red indicates it is required):

   action  Action what the init has to do with this entry.
        choices: [boot, bootwait, hold, initdefault, 'off', once, ondemand, powerfail, powerwait, respawn,
          sysinit, wait]
        default: null
        type: str

   [1mcommand[0m  What command has to run.
        type: str

   insertafter  After which inittabline should the new entry inserted.
        default: null
        type: str

   [1mname[0m    Name of the `inittab' entry.
        aliases: [service]
        type: str

   [1mrunlevel[0m  Runlevel of the entry.
        type: str

   state   Whether the entry should be present or absent in the
           inittab file.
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

[1mNOTES:[0m
      * The changes are persistent across reboots.
      * You need root rights to read or adjust the inittab with
        the `lsitab', `chitab', `mkitab' or `rmitab' commands.
      * Tested on AIX 7.1.

[1mREQUIREMENTS:[0m  itertools


[1mAUTHOR[0m: Joris Weijters (@molekuul)

[1mEXAMPLES:[0m
# Add service startmyservice to the inittab, directly after service existingservice.
- name: Add startmyservice to inittab
  community.general.aix_inittab:
    name: startmyservice
    runlevel: 4
    action: once
    command: echo hello
    insertafter: existingservice
    state: present
  become: true

# Change inittab entry startmyservice to runlevel "2" and processaction "wait".
- name: Change startmyservice to inittab
  community.general.aix_inittab:
    name: startmyservice
    runlevel: 2
    action: wait
    command: echo hello
    state: present
  become: true

- name: Remove startmyservice from inittab
  community.general.aix_inittab:
    name: startmyservice
    runlevel: 2
    action: wait
    command: echo hello
    state: absent
  become: true

[1mRETURN VALUES:[0m

   changed  Whether the `inittab' changed or not.
        returned: always
        sample: true
        type: bool

   msg     Action done with the `inittab' entry.
        returned: changed
        sample: changed inittab entry startmyservice
        type: str

   name    Name of the adjusted `inittab' entry.
        returned: always
        sample: startmyservice
        type: str

