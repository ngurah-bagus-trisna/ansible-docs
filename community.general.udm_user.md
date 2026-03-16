> MODULE [1mcommunity.general.udm_user[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/udm_user.py)

  This module allows to manage posix users on a univention corporate
  server (UCS). It uses the Python API of the UCS to create a new
  object or edit it.

[1mOPTIONS[0m (red indicates it is required):

   birthday  Birthday.
        default: null
        type: str

   city    City of users business address.
        default: null
        type: str

   country  Country of users business address.
        default: null
        type: str

   department_number  Department number of users business address.
        aliases: [departmentNumber]
        default: null
        type: str

   description  Description (not gecos).
        default: null
        type: str

   display_name  Display name (not gecos).
        aliases: [displayName]
        default: null
        type: str

   email   A list of e-mail addresses.
        default: ['']
        elements: str
        type: list

   employee_number  Employee number.
        aliases: [employeeNumber]
        default: null
        type: str

   employee_type  Employee type.
        aliases: [employeeType]
        default: null
        type: str

   firstname  First name. Required if `state=present'.
        default: null
        type: str

   gecos   GECOS.
        default: null
        type: str

   groups  POSIX groups, the LDAP DNs of the groups is found with the
           LDAP filter for each group as $GROUP:
           `(&(objectClass=posixGroup)(cn=$GROUP))'.
        default: []
        elements: str
        type: list

   home_share  Home NFS share. Must be a LDAP DN, for example
               `cn=home,cn=shares,ou=school,dc=example,dc=com'.
        aliases: [homeShare]
        default: null
        type: str

   home_share_path  Path to home NFS share, inside the homeShare.
        aliases: [homeSharePath]
        default: null
        type: str

   home_telephone_number  List of private telephone numbers.
        aliases: [homeTelephoneNumber]
        default: []
        elements: str
        type: list

   homedrive  Windows home drive, for example `"H:"'.
        default: null
        type: str

   lastname  Last name. Required if `state=present'.
        default: null
        type: str

   mail_alternative_address  List of alternative e-mail addresses.
        aliases: [mailAlternativeAddress]
        default: []
        elements: str
        type: list

   mail_home_server  FQDN of mail server.
        aliases: [mailHomeServer]
        default: null
        type: str

   mail_primary_address  Primary e-mail address.
        aliases: [mailPrimaryAddress]
        default: null
        type: str

   mobile_telephone_number  Mobile phone number.
        aliases: [mobileTelephoneNumber]
        default: []
        elements: str
        type: list

   organisation  Organisation.
        aliases: [organization]
        default: null
        type: str

   ou      Organizational Unit inside the LDAP Base DN, for example
           `school' for LDAP OU `ou=school,dc=example,dc=com'.
        default: ''
        type: str

   overridePWHistory  Override password history.
        aliases: [override_pw_history]
        default: false
        type: bool

   overridePWLength  Override password check.
        aliases: [override_pw_length]
        default: false
        type: bool

   pager_telephonenumber  List of pager telephone numbers.
        aliases: [pagerTelephonenumber]
        default: []
        elements: str
        type: list

   password  Password. Required if `state=present'.
        default: null
        type: str

   phone   List of telephone numbers.
        default: []
        elements: str
        type: list

   position  Define the whole position of users object inside the LDAP
             tree, for example
             `cn=employee,cn=users,ou=school,dc=example,dc=com'.
        default: ''
        type: str

   postcode  Postal code of users business address.
        default: null
        type: str

   primary_group  Primary group. This must be the group LDAP DN.
                  If not specified, it defaults to `cn=Domain
                  Users,cn=groups,$LDAP_BASE_DN'.
        aliases: [primaryGroup]
        default: null
        type: str

   profilepath  Windows profile directory.
        default: null
        type: str

   pwd_change_next_login  Change password on next login.
        aliases: [pwdChangeNextLogin]
        choices: ['0', '1']
        default: null
        type: str

   room_number  Room number of users business address.
        aliases: [roomNumber]
        default: null
        type: str

   samba_privileges  Samba privilege, like allow printer
                     administration, do domain join.
        aliases: [sambaPrivileges]
        default: []
        elements: str
        type: list

   samba_user_workstations  Allow the authentication only on this
                            Microsoft Windows host.
        aliases: [sambaUserWorkstations]
        default: []
        elements: str
        type: list

   sambahome  Windows home path, for example `'\\$FQDN\$USERNAME''.
        default: null
        type: str

   scriptpath  Windows logon script.
        default: null
        type: str

   secretary  A list of superiors as LDAP DNs.
        default: []
        elements: str
        type: list

   serviceprovider  Enable user for the following service providers.
        default: ['']
        elements: str
        type: list

   shell   Login shell.
        default: /bin/bash
        type: str

   state   Whether the user is present or not.
        choices: [present, absent]
        default: present
        type: str

   street  Street of users business address.
        default: null
        type: str

   subpath  LDAP subpath inside the organizational unit, for example
            `cn=teachers,cn=users' for LDAP container
            `cn=teachers,cn=users,dc=example,dc=com'.
        default: cn=users
        type: str

   title   Title, for example `Prof.'.
        default: null
        type: str

   unixhome  Unix home directory.
             If not specified, it defaults to `/home/$USERNAME'.
        default: null
        type: str

   update_password  `always' updates passwords if they differ.
                    `on_create' only sets the password for newly
                    created users.
        choices: [always, on_create]
        default: always
        type: str

   userexpiry  Account expiry date, for example `1999-12-31'.
               If not specified, it defaults to the current day plus
               one year.
        default: null
        type: str

   [1musername[0m  User name.
        aliases: [name]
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

[1mNOTES:[0m
      * This module requires the deprecated crypt Python module
        <https://docs.python.org/3.12/library/crypt.html>
        library which was removed from Python 3.13. For Python
        3.13 or newer, you need to install legacycrypt
        <https://pypi.org/project/legacycrypt/>.

[1mREQUIREMENTS:[0m  legacycrypt (on Python 3.13 or newer)


[1mAUTHOR[0m: Tobias Rüetschi (@keachi)

[1mEXAMPLES:[0m
- name: Create a user on a UCS
  community.general.udm_user:
    name: FooBar
    password: secure_password
    firstname: Foo
    lastname: Bar

- name: Create a user with the DN uid=foo,cn=teachers,cn=users,ou=school,dc=school,dc=example,dc=com
  community.general.udm_user:
    name: foo
    password: secure_password
    firstname: Foo
    lastname: Bar
    ou: school
    subpath: 'cn=teachers,cn=users'

# or define the position
- name: Create a user with the DN uid=foo,cn=teachers,cn=users,ou=school,dc=school,dc=example,dc=com
  community.general.udm_user:
    name: foo
    password: secure_password
    firstname: Foo
    lastname: Bar
    position: 'cn=teachers,cn=users,ou=school,dc=school,dc=example,dc=com'

