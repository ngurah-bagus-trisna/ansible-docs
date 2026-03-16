> MODULE [1mcommunity.general.yum_versionlock[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/yum_versionlock.py)

  This module adds installed packages to yum versionlock to prevent
  the package(s) from being updated.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Package name or a list of package names with optional
           version or wildcards.
           Specifying versions is supported since community.general
           7.2.0.
        elements: str
        type: list

   state   If state is `present', package(s) is/are added to yum
           versionlock list.
           If state is `absent', package(s) is/are removed from yum
           versionlock list.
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
      * Requires yum-plugin-versionlock package on the remote
        node.

[1mREQUIREMENTS:[0m  yum, yum-versionlock


[1mAUTHOR[0m: Florian Paul Azim Hoberg (@gyptazy), Amin Vakil (@aminvakil)

[1mEXAMPLES:[0m
- name: Prevent Apache / httpd from being updated
  community.general.yum_versionlock:
    state: present
    name:
      - httpd

- name: Prevent Apache / httpd version 2.4.57-2 from being updated
  community.general.yum_versionlock:
    state: present
    name:
      - httpd-0:2.4.57-2.el9

- name: Prevent multiple packages from being updated
  community.general.yum_versionlock:
    state: present
    name:
      - httpd
      - nginx
      - haproxy
      - curl

- name: Remove lock from Apache / httpd to be updated again
  community.general.yum_versionlock:
    state: absent
    name: httpd

[1mRETURN VALUES:[0m

   packages  A list of package(s) in versionlock list.
        elements: str
        returned: success
        sample: [httpd]
        type: list

   state   State of package(s).
        returned: success
        sample: present
        type: str

