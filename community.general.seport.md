> MODULE [1mcommunity.general.seport[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/seport.py)

  Manages SELinux network port type definitions.

[1mOPTIONS[0m (red indicates it is required):

   ignore_selinux_state  Run independent of selinux runtime state.
        default: false
        type: bool

   local   Work with local modifications only.
        default: false
        type: bool

   [1mports[0m   Ports or port ranges.
           Can be a list (since 2.6) or comma separated string.
        elements: str
        type: list

   [1mproto[0m   Protocol for the specified port.
        choices: [tcp, udp]
        type: str

   reload  Reload SELinux policy after commit.
        default: true
        type: bool

   [1msetype[0m  SELinux type for the specified port.
        type: str

   state   Desired boolean value.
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
      * Not tested on any Debian based system.

[1mREQUIREMENTS:[0m  libselinux-python, policycoreutils-python


[1mAUTHOR[0m: Dan Keder (@dankeder)

[1mEXAMPLES:[0m
- name: Allow Apache to listen on tcp port 8888
  community.general.seport:
    ports: 8888
    proto: tcp
    setype: http_port_t
    state: present

- name: Allow sshd to listen on tcp port 8991
  community.general.seport:
    ports: 8991
    proto: tcp
    setype: ssh_port_t
    state: present

- name: Allow memcached to listen on tcp ports 10000-10100 and 10112
  community.general.seport:
    ports: 10000-10100,10112
    proto: tcp
    setype: memcache_port_t
    state: present

- name: Allow memcached to listen on tcp ports 10000-10100 and 10112
  community.general.seport:
    ports:
      - 10000-10100
      - 10112
    proto: tcp
    setype: memcache_port_t
    state: present

- name: Remove tcp port 22 local modification if exists
  community.general.seport:
    ports: 22
    protocol: tcp
    setype: ssh_port_t
    state: absent
    local: true

