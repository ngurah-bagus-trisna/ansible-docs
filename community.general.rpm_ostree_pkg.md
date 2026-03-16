> MODULE [1mcommunity.general.rpm_ostree_pkg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/rpm_ostree_pkg.py)

  Install or uninstall overlay additional packages using `rpm-ostree'
  command.

[1mOPTIONS[0m (red indicates it is required):

   apply_live  Adds the options `--apply-live' when `state=present'.
               Option is ignored when `state=absent'.
               For more information, please see
               https://coreos.github.io/rpm-ostree/apply-live/.
        default: false
        type: bool

   [1mname[0m    Name of overlay package to install or remove.
        aliases: [pkg]
        elements: str
        type: list

   state   State of the overlay package.
           `present' simply ensures that a desired package is
           installed.
           `absent' removes the specified package.
        choices: [absent, present]
        default: present
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mAUTHOR[0m: Dusty Mabe (@dustymabe), Abhijeet Kasurde (@Akasurde)

[1mEXAMPLES:[0m
- name: Install overlay package
  community.general.rpm_ostree_pkg:
    name: nfs-utils
    state: present

- name: Remove overlay package
  community.general.rpm_ostree_pkg:
    name: nfs-utils
    state: absent

- name: Apply the overlay package live
  community.general.rpm_ostree_pkg:
    name: nfs-utils
    state: present
    apply_live: true

# In case a different transaction is currently running the module would fail.
# Adding a delay can help mitigate this problem:
- name: Install overlay package
  community.general.rpm_ostree_pkg:
    name: nfs-utils
    state: present
  register: rpm_ostree_pkg
  until: rpm_ostree_pkg is not failed
  retries: 10
  dealy: 30

[1mRETURN VALUES:[0m

   action  Action performed.
        returned: always
        sample: install
        type: str

   changed  State changes.
        returned: always
        sample: true
        type: bool

   cmd     Full command used for performed action.
        returned: always
        sample: rpm-ostree uninstall --allow-inactive --idempotent --unchanged-exit-77 nfs-utils
        type: str

   needs_reboot  Determine if machine needs a reboot to apply current
                 changes.
        returned: success
        sample: true
        type: bool

   packages  A list of packages specified.
        returned: always
        sample: [nfs-utils]
        type: list

   rc      Return code of rpm-ostree command.
        returned: always
        sample: 0
        type: int

   stderr  Stderr of rpm-ostree command.
        returned: always
        sample: ''
        type: str

   stdout  Stdout of rpm-ostree command.
        returned: always
        sample: Staging deployment...done\n...
        type: str

