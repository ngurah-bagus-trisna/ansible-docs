> MODULE [1mcommunity.general.atomic_image[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/atomic_image.py)

  Manage the container images on the atomic host platform.
  Allows to execute the commands specified by the RUN label in the
  container image when present.
[1mDEPRECATED: [0m
	Reason: Project Atomic was sunset by the end of 2019.
	Will be removed in: community.general 13.0.0
	Alternatives: There is none.

[1mOPTIONS[0m (red indicates it is required):

   backend  Define the backend where the image is pulled.
        choices: [docker, ostree]
        default: null
        type: str

   [1mname[0m    Name of the container image.
        type: str

   started  Start or stop the container.
        default: true
        type: bool

   state   The state of the container image.
           The state `latest' will ensure container image is upgraded
           to the latest version and forcefully restart container, if
           running.
        choices: [absent, latest, present]
        default: latest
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

[1mNOTES:[0m
      * According to https://projectatomic.io/ the project has
        been sunset around 2019/2020, in favor of `podman' and
        Fedora CoreOS.

[1mREQUIREMENTS:[0m  atomic


[1mAUTHOR[0m: Saravanan KR (@krsacme)

[1mEXAMPLES:[0m
- name: Execute the run command on rsyslog container image (atomic run rhel7/rsyslog)
  community.general.atomic_image:
    name: rhel7/rsyslog
    state: latest

- name: Pull busybox to the OSTree backend
  community.general.atomic_image:
    name: busybox
    state: latest
    backend: ostree

[1mRETURN VALUES:[0m

   msg     The command standard output.
        returned: always
        sample: 'Using default tag: latest ...'
        type: str

