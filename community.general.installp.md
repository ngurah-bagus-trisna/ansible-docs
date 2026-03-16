> MODULE [1mcommunity.general.installp[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/installp.py)

  Manage packages using 'installp' on AIX.

[1mOPTIONS[0m (red indicates it is required):

   accept_license  Whether to accept the license for the package(s).
        default: false
        type: bool

   [1mname[0m    One or more packages to install or remove.
           Use `all' to install all packages available on informed
           `repository_path'.
        aliases: [pkg]
        elements: str
        type: list

   repository_path  Path with AIX packages (required to install).
        default: null
        type: path

   state   Whether the package needs to be present on or absent from
           the system.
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
      * If the package is already installed, even the
        package/fileset is new, the module will not install it.

[1mAUTHOR[0m: Kairo Araujo (@kairoaraujo)

[1mEXAMPLES:[0m
- name: Install package foo
  community.general.installp:
    name: foo
    repository_path: /repository/AIX71/installp/base
    accept_license: true
    state: present

- name: Install bos.sysmgt that includes bos.sysmgt.nim.master, bos.sysmgt.nim.spot
  community.general.installp:
    name: bos.sysmgt
    repository_path: /repository/AIX71/installp/base
    accept_license: true
    state: present

- name: Install bos.sysmgt.nim.master only
  community.general.installp:
    name: bos.sysmgt.nim.master
    repository_path: /repository/AIX71/installp/base
    accept_license: true
    state: present

- name: Install bos.sysmgt.nim.master and bos.sysmgt.nim.spot
  community.general.installp:
    name: bos.sysmgt.nim.master, bos.sysmgt.nim.spot
    repository_path: /repository/AIX71/installp/base
    accept_license: true
    state: present

- name: Remove packages bos.sysmgt.nim.master
  community.general.installp:
    name: bos.sysmgt.nim.master
    state: absent

