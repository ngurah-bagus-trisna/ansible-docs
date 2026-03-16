> MODULE [1mansible.posix.sysctl[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/sysctl.py)

  This module manipulates sysctl entries and optionally performs a
  `/sbin/sysctl -p' after changing them.

[1mOPTIONS[0m (red indicates it is required):

   ignoreerrors  Use this option to ignore errors about unknown keys.
        default: false
        type: bool

   [1mname[0m    The dot-separated path (also known as [4mkey[0m)
           specifying the sysctl variable.
        aliases: [key]
        type: str

   reload  If `true', performs a [4m/sbin/sysctl -p[0m if the
           `sysctl_file' is updated. If `false', does not reload
           [4msysctl[0m even if the `sysctl_file' is updated.
        default: true
        type: bool

   state   Whether the entry should be present or absent in the sysctl
           file.
        choices: [present, absent]
        default: present
        type: str

   sysctl_file  Specifies the absolute path to `sysctl.conf', if not
                `/etc/sysctl.conf'.
        default: /etc/sysctl.conf
        type: path

   sysctl_set  Verify token value with the sysctl command and set with
               -w if necessary.
        default: false
        type: bool

   value   Desired value of the sysctl key.
        aliases: [val]
        default: null
        type: str

[1mAUTHOR[0m: David CHANIAL (@davixx)

[1mEXAMPLES:[0m
# Set vm.swappiness to 5 in /etc/sysctl.conf
- ansible.posix.sysctl:
    name: vm.swappiness
    value: '5'
    state: present

# Remove kernel.panic entry from /etc/sysctl.conf
- ansible.posix.sysctl:
    name: kernel.panic
    state: absent
    sysctl_file: /etc/sysctl.conf

# Set kernel.panic to 3 in /tmp/test_sysctl.conf
- ansible.posix.sysctl:
    name: kernel.panic
    value: '3'
    sysctl_file: /tmp/test_sysctl.conf
    reload: false

# Set ip forwarding on in /proc and verify token value with the sysctl command
- ansible.posix.sysctl:
    name: net.ipv4.ip_forward
    value: '1'
    sysctl_set: true

# Set ip forwarding on in /proc and in the sysctl file and reload if necessary
- ansible.posix.sysctl:
    name: net.ipv4.ip_forward
    value: '1'
    sysctl_set: true
    state: present
    reload: true

