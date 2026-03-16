> MODULE [1mcommunity.general.sysrc[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sysrc.py)

  Manages `/etc/rc.conf' for FreeBSD.

[1mOPTIONS[0m (red indicates it is required):

   delim   Delimiter to be used instead of `" "' (space).
           Only used when `state=value_present' or
           `state=value_absent'.
        default: ' '
        type: str

   jail    Name or ID of the jail to operate on.
        default: null
        type: str

   [1mname[0m    Name of variable in `/etc/rc.conf' to manage.
        type: str

   path    Path to file to use instead of `/etc/rc.conf'.
        default: /etc/rc.conf
        type: str

   state   Use `present' to add the variable.
           Use `absent' to remove the variable.
           Use `value_present' to add the value to the existing
           variable.
           Use `value_absent' to remove the value from the existing
           variable.
        choices: [absent, present, value_present, value_absent]
        default: present
        type: str

   value   The value to set when `state=present'.
           The value to add when `state=value_present'.
           The value to remove when `state=value_absent'.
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
      * The `name' cannot contain periods as sysrc does not
        support OID style names.

[1mAUTHOR[0m: David Lundgren (@dlundgren)

[1mEXAMPLES:[0m
# enable mysql in the /etc/rc.conf
- name: Configure mysql pid file
  community.general.sysrc:
    name: mysql_pidfile
    value: "/var/run/mysqld/mysqld.pid"

# enable accf_http kld in the boot loader
- name: Enable accf_http kld
  community.general.sysrc:
    name: accf_http_load
    state: present
    value: "YES"
    path: /boot/loader.conf

# add gif0 to cloned_interfaces
- name: Add gif0 interface
  community.general.sysrc:
    name: cloned_interfaces
    state: value_present
    value: "gif0"

# enable nginx on a jail
- name: Enable nginx in test jail
  community.general.sysrc:
    name: nginx_enable
    value: "YES"
    jail: testjail

[1mRETURN VALUES:[0m

   changed  Return changed for sysrc actions.
        returned: always
        sample: true
        type: bool

