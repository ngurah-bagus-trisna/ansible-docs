> MODULE [1mcommunity.general.udm_group[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/udm_group.py)

  This module allows to manage user groups on a univention corporate
  server (UCS). It uses the Python API of the UCS to create a new
  object or edit it.

[1mOPTIONS[0m (red indicates it is required):

   description  Group description.
        default: null
        type: str

   [1mname[0m    Name of the POSIX group.
        type: str

   ou      LDAP OU, for example `school' for LDAP OU
           `ou=school,dc=example,dc=com'.
        default: ''
        type: str

   position  Define the whole LDAP position of the group, for example
             `cn=g123m-1A,cn=classes,cn=schueler,cn=groups,ou=schule,dc=example,dc=com'.
        default: ''
        type: str

   state   Whether the group is present or not.
        choices: [present, absent]
        default: present
        type: str

   subpath  Subpath inside the OU, for example
            `cn=classes,cn=students,cn=groups'.
        default: cn=groups
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: partial

[1mAUTHOR[0m: Tobias Rüetschi (@keachi)

[1mEXAMPLES:[0m
- name: Create a POSIX group
  community.general.udm_group:
    name: g123m-1A

# Create a POSIX group with the exact DN
# C(cn=g123m-1A,cn=classes,cn=students,cn=groups,ou=school,dc=school,dc=example,dc=com)
- name: Create a POSIX group with a DN
  community.general.udm_group:
    name: g123m-1A
    subpath: 'cn=classes,cn=students,cn=groups'
    ou: school

# or
- name: Create a POSIX group with a DN
  community.general.udm_group:
    name: g123m-1A
    position: 'cn=classes,cn=students,cn=groups,ou=school,dc=school,dc=example,dc=com'

