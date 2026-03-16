> MODULE [1mcommunity.general.selogin[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/selogin.py)

  Manages linux user to SELinux user mapping.

[1mOPTIONS[0m (red indicates it is required):

   ignore_selinux_state  Run independent of selinux runtime state.
        default: false
        type: bool

   [1mlogin[0m   A Linux user.
        type: str

   reload  Reload SELinux policy after commit.
        default: true
        type: bool

   selevel  MLS/MCS Security Range (MLS/MCS Systems only) SELinux
            Range for SELinux login mapping defaults to the SELinux
            user record range.
        aliases: [serange]
        default: s0
        type: str

   seuser  SELinux user name.
        default: null
        type: str

   state   Desired mapping value.
        choices: [present, absent]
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
      * Not tested on any debian based system.

[1mREQUIREMENTS:[0m  libselinux, policycoreutils


[1mAUTHOR[0m: Dan Keder (@dankeder), Petr Lautrbach (@bachradsusi), James Cassell (@jamescassell)

[1mEXAMPLES:[0m
- name: Modify the default user on the system to the guest_u user
  community.general.selogin:
    login: __default__
    seuser: guest_u
    state: present

- name: Assign gijoe user on an MLS machine a range and to the staff_u user
  community.general.selogin:
    login: gijoe
    seuser: staff_u
    serange: SystemLow-Secret
    state: present

- name: Assign all users in the engineering group to the staff_u user
  community.general.selogin:
    login: '%engineering'
    seuser: staff_u
    state: present

