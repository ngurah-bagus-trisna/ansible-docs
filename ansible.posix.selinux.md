> MODULE [1mansible.posix.selinux[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/selinux.py)

  Configures the SELinux mode and policy.
  A reboot may be required after usage.
  Ansible will not issue this reboot but will let you know when it is
  required.

[1mOPTIONS[0m (red indicates it is required):

   configfile  The path to the SELinux configuration file, if
               non-standard.
        aliases: [conf, file]
        default: /etc/selinux/config
        type: str

   policy  The name of the SELinux policy to use (e.g. `targeted')
           will be required if [4mstate[0m is not `disabled'.
        default: null
        type: str

   [1mstate[0m   The SELinux mode.
        choices: [disabled, enforcing, permissive]
        type: str

   update_kernel_param  If set to [4mtrue[0m, will update also the
                        kernel boot parameters when disabling/enabling
                        SELinux.
                        The `grubby' tool must be present on the
                        target system for this to work.
        default: false
        type: bool

[1mREQUIREMENTS:[0m  libselinux-python


[1mAUTHOR[0m: Derek Carter (@goozbach) <goozbach@friocorte.com>

[1mEXAMPLES:[0m
- name: Enable SELinux
  ansible.posix.selinux:
    policy: targeted
    state: enforcing

- name: Put SELinux in permissive mode, logging actions that would be blocked.
  ansible.posix.selinux:
    policy: targeted
    state: permissive

- name: Disable SELinux
  ansible.posix.selinux:
    state: disabled

[1mRETURN VALUES:[0m

   configfile  Path to SELinux configuration file.
        returned: always
        sample: /etc/selinux/config
        type: str

   msg     Messages that describe changes that were made.
        returned: always
        sample: Config SELinux state changed from 'disabled' to 'permissive'
        type: str

   policy  Name of the SELinux policy.
        returned: always
        sample: targeted
        type: str

   reboot_required  Whether or not an reboot is required for the
                    changes to take effect.
        returned: always
        sample: true
        type: bool

   state   SELinux mode.
        returned: always
        sample: enforcing
        type: str

