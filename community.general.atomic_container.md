> MODULE [1mcommunity.general.atomic_container[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/atomic_container.py)

  Manage the containers on the atomic host platform.
  Allows to manage the lifecycle of a container on the atomic host
  platform.
[1mDEPRECATED: [0m
	Reason: Project Atomic was sunset by the end of 2019.
	Will be removed in: community.general 13.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   [1mbackend[0m  Define the backend to use for the container.
        choices: [docker, ostree]
        type: str

   [1mimage[0m   The image to use to install the container.
        type: str

   mode    Define if it is an user or a system container.
        choices: [user, system]
        default: null
        type: str

   [1mname[0m    Name of the container.
        type: str

   rootfs  Define the rootfs of the image.
        default: null
        type: str

   state   State of the container.
        choices: [absent, latest, present, rollback]
        default: latest
        type: str

   values  Values for the installation of the container.
           This option is permitted only with mode 'user' or 'system'.
           The values specified here will be used at installation time
           as --set arguments for atomic install.
        default: []
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * According to https://projectatomic.io/ the project has
        been sunset around 2019/2020, in favor of `podman' and
        Fedora CoreOS.

[1mREQUIREMENTS:[0m  atomic


[1mAUTHOR[0m: Giuseppe Scrivano (@giuseppe)

[1mEXAMPLES:[0m
- name: Install the etcd system container
  community.general.atomic_container:
    name: etcd
    image: rhel/etcd
    backend: ostree
    state: latest
    mode: system
    values:
      - ETCD_NAME=etcd.server

- name: Uninstall the etcd system container
  community.general.atomic_container:
    name: etcd
    image: rhel/etcd
    backend: ostree
    state: absent
    mode: system

[1mRETURN VALUES:[0m

   msg     The command standard output.
        returned: always
        sample: 'Using default tag: latest ...'
        type: str

