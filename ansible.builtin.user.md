> MODULE [1mansible.builtin.user[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/user.py)

  Manage user accounts and user attributes.
  For Windows targets, use the ansible.windows.win_user module
  instead.

[1mOPTIONS[0m (red indicates it is required):

   append  If `true', add the user to the groups specified in
           `groups'.
           If `false', user will only be added to the groups specified
           in `groups', removing them from all other groups.
        default: false
        type: bool

   authorization  Sets the authorization of the user.
                  Can set multiple authorizations using comma
                  separation.
                  To delete all authorizations, use
                  `authorization='''.
                  Currently supported on Illumos/Solaris. Does nothing
                  when used with other platforms.
        default: null
        type: str

   comment  Optionally sets the description (aka [4mGECOS[0m) of
            user account.
            On macOS, this defaults to the `name' option.
        default: null
        type: str

   create_home  Unless set to `false', a home directory will be made
                for the user when the account is created or if the
                home directory does not exist.
                Changed from `createhome' to `create_home' in Ansible
                2.5.
        aliases: [createhome]
        default: true
        type: bool

   expires  An expiry time for the user in epoch, it will be ignored
            on platforms that do not support this.
            Currently supported on GNU/Linux, FreeBSD, and
            DragonFlyBSD.
            Since Ansible 2.6 you can remove the expiry time by
            specifying a negative value. Currently supported on
            GNU/Linux and FreeBSD.
        default: null
        type: float

   force   This only affects `state=absent', it forces removal of the
           user and associated directories on supported platforms.
           The behavior is the same as `userdel --force', check the
           man page for `userdel' on your system for details and
           support.
           When used with `generate_ssh_key=yes' this forces an
           existing key to be overwritten.
        default: false
        type: bool

   generate_ssh_key  Whether to generate a SSH key for the user in
                     question.
                     This will [1mnot[0m overwrite an existing SSH
                     key unless used with `force=yes'.
        default: false
        type: bool

   group   Optionally sets the user's primary group (takes a group
           name).
           On macOS, this defaults to `staff'.
        default: null
        type: str

   groups  A list of supplementary groups which the user is also a
           member of.
           By default, the user is removed from all other groups.
           Configure `append' to modify this.
           When set to an empty string `''', the user is removed from
           all groups except the primary group.
           Before Ansible 2.3, the only input format allowed was a
           comma separated string.
        default: null
        elements: str
        type: list

   hidden  macOS only, optionally hide the user from the login window
           and system preferences.
           The default will be `true' if the `system' option is used.
        default: null
        type: bool

   home    Optionally set the user's home directory.
        default: null
        type: path

   local   Forces the use of "local" command alternatives on platforms
           that implement it.
           This is useful in environments that use centralized
           authentication when you want to manipulate the local users
           (in other words, it uses `luseradd' instead of `useradd').
           This will check `/etc/passwd' for an existing account
           before invoking commands. If the local account database
           exists somewhere other than `/etc/passwd', this setting
           will not work properly.
           This requires that the above commands as well as
           `/etc/passwd' must exist on the target host, otherwise it
           will be a fatal error.
        default: false
        type: bool

   login_class  Optionally sets the user's login class, a feature of
                most BSD OSs.
        default: null
        type: str

   move_home  If set to `true' when used with `home', attempt to move
              the user's old home directory to the specified directory
              if it isn't there already and the old home exists.
        default: false
        type: bool

   [1mname[0m    Name of the user to create, remove or modify.
        aliases: [user]
        type: str

   non_unique  Optionally when used with the `-u' option, this option
               allows to change the user ID to a non-unique value.
        default: false
        type: bool

   password  If provided, set the user's password to the provided
             encrypted hash (Linux) or plain text password (macOS).
             [1mLinux/Unix/POSIX:[0m Enter the hashed password as
             the value.
             See FAQ entry
             <https://docs.ansible.com/ansible/latest/reference_appendices/faq.html#how-do-i-generate-encrypted-passwords-for-the-user-module>
             for details on various ways to generate the hash of a
             password.
             To create an account with a locked/disabled password on
             Linux systems, set this to `'!'' or `'*''.
             To create an account with a locked/disabled password on
             OpenBSD, set this to `'*************''.
             [1mOS X/macOS:[0m Enter the cleartext password as the
             value. Be sure to take relevant security precautions.
             On macOS, the password specified in the `password' option
             will always be set, regardless of whether the user
             account already exists or not.
             When the password is passed as an argument, the
             ansible.builtin.user module will always return changed to
             `true' for macOS systems. Since macOS no longer provides
             access to the hashed passwords directly.
        default: null
        type: str

   password_expire_account_disable  Number of days after a password
                                    expires until the account is
                                    disabled.
                                    Currently supported on AIX, Linux,
                                    NetBSD, OpenBSD.
        default: null
        type: int

   password_expire_max  Maximum number of days between password
                        change.
                        Supported on Linux only.
        default: null
        type: int

   password_expire_min  Minimum number of days between password
                        change.
                        Supported on Linux only.
        default: null
        type: int

   password_expire_warn  Number of days of warning before password
                         expires.
                         Supported on Linux only.
        default: null
        type: int

   password_lock  Lock the password (`usermod -L', `usermod -U', `pw
                  lock').
                  Implementation differs by platform. This option does
                  not always mean the user cannot login using other
                  methods.
                  This option does not disable the user, only lock the
                  password.
                  This must be set to `false' in order to unlock a
                  currently locked password. The absence of this
                  parameter will not unlock a password.
                  Currently supported on Linux, FreeBSD, DragonFlyBSD,
                  NetBSD, OpenBSD.
        default: null
        type: bool

   profile  Sets the profile of the user.
            Can set multiple profiles using comma separation.
            To delete all the profiles, use `profile='''.
            Currently supported on Illumos/Solaris. Does nothing when
            used with other platforms.
        default: null
        type: str

   remove  This only affects `state=absent', it attempts to remove
           directories associated with the user.
           The behavior is the same as `userdel --remove', check the
           man page for details and support.
        default: false
        type: bool

   role    Sets the role of the user.
           Can set multiple roles using comma separation.
           To delete all roles, use `role='''.
           Currently supported on Illumos/Solaris. Does nothing when
           used with other platforms.
        default: null
        type: str

   seuser  Optionally sets the `seuser' type `user_u' on SELinux
           enabled systems.
        default: null
        type: str

   shell   Optionally set the user's shell.
           On macOS, before Ansible 2.5, the default shell for
           non-system users was `/usr/bin/false'. Since Ansible 2.5,
           the default shell for non-system users on macOS is
           `/bin/bash'.
           On other operating systems, the default shell is determined
           by the underlying tool invoked by this module. See Notes
           for a per platform list of invoked tools.
           From Ansible 2.18, the type is changed to [4mpath[0m from
           [4mstr[0m.
        default: null
        type: path

   skeleton  Optionally set a home skeleton directory.
             Requires `create_home' option!
        default: null
        type: str

   ssh_key_bits  Optionally specify number of bits in SSH key to
                 create.
                 The default value depends on `ssh-keygen'.
        default: null
        type: int

   ssh_key_comment  Optionally define the comment for the SSH key.
        default: ansible-generated on $HOSTNAME
        type: str

   ssh_key_file  Optionally specify the SSH key filename.
                 If this is a relative filename then it will be
                 relative to the user's home directory.
                 This parameter defaults to `.ssh/id_rsa'.
        default: null
        type: path

   ssh_key_passphrase  Set a passphrase for the SSH key.
                       If no passphrase is provided, the SSH key will
                       default to having no passphrase.
        default: null
        type: str

   ssh_key_type  Optionally specify the type of SSH key to generate.
                 Available SSH key types will depend on implementation
                 present on target host.
        default: rsa
        type: str

   state   Whether the account should exist or not, taking action if
           the state is different from what is stated.
           See this FAQ entry
           <https://docs.ansible.com/ansible/latest/reference_appendices/faq.html#running-on-macos-as-a-target>
           for additional requirements when removing users on macOS
           systems.
        choices: [absent, present]
        default: present
        type: str

   system  When creating an account `state=present', setting this to
           `true' makes the user a system account.
           This setting cannot be changed on existing users.
        default: false
        type: bool

   uid     Optionally sets the [4mUID[0m of the user.
        default: null
        type: int

   uid_max  Sets the UID_MAX value for user creation.
            Overwrites /etc/login.defs default value.
            Currently supported on Linux. Does nothing when used with
            other platforms.
            Requires `local' is omitted or `False'.
        default: null
        type: int

   uid_min  Sets the UID_MIN value for user creation.
            Overwrites /etc/login.defs default value.
            Currently supported on Linux. Does nothing when used with
            other platforms.
            Requires `local' is omitted or `False'.
        default: null
        type: int

   umask   Sets the umask of the user.
           Currently supported on Linux. Does nothing when used with
           other platforms.
           Requires `local' is omitted or `false'.
        default: null
        type: str

   update_password  `always' will update passwords if they differ.
                    `on_create' will only set the password for newly
                    created users.
        choices: [always, on_create]
        default: always
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: none

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mNOTES:[0m
      * There are specific requirements per platform on user
        management utilities. However they generally come
        pre-installed with the system and Ansible will require
        they are present at runtime. If they are not, a
        descriptive error message will be shown.
      * On SunOS platforms, the shadow file is backed up
        automatically since this module edits it directly. On
        other platforms, the shadow file is backed up by the
        underlying tools used by this module.
      * On macOS, this module uses `dscl' to create, modify, and
        delete accounts. `dseditgroup' is used to modify group
        membership. Accounts are hidden from the login window by
        modifying
        `/Library/Preferences/com.apple.loginwindow.plist'.
      * On FreeBSD, this module uses `pw useradd' and `chpass'
        to create, `pw usermod' and `chpass' to modify, `pw
        userdel' remove, `pw lock' to lock, and `pw unlock' to
        unlock accounts.
      * On all other platforms, this module uses `useradd' to
        create, `usermod' to modify, and `userdel' to remove
        accounts.

[1mSEE ALSO:[0m
      * Module ansible.posix.authorized_key
      * Module ansible.builtin.group
           The official documentation on the
           ansible.builtin.group module.
           https://docs.ansible.com/ansible-core/2.20/collections/ansible/builtin/group_module.html
      * Module ansible.windows.win_user

[1mAUTHOR[0m: Stephen Fromm (@sfromm)

[1mEXAMPLES:[0m
- name: Add the user 'johnd' with a specific uid and a primary group of 'admin'
  ansible.builtin.user:
    name: johnd
    comment: John Doe
    uid: 1040
    group: admin

- name: Create a user 'johnd' with a home directory
  ansible.builtin.user:
    name: johnd
    create_home: yes

- name: Add the user 'james' with a bash shell, appending the group 'admins' and 'developers' to the user's groups
  ansible.builtin.user:
    name: james
    shell: /bin/bash
    groups: admins,developers
    append: yes

- name: Remove the user 'johnd'
  ansible.builtin.user:
    name: johnd
    state: absent
    remove: yes

- name: Create a 2048-bit SSH key for user jsmith in ~jsmith/.ssh/id_rsa
  ansible.builtin.user:
    name: jsmith
    generate_ssh_key: yes
    ssh_key_bits: 2048
    ssh_key_file: .ssh/id_rsa

- name: Added a consultant whose account you want to expire
  ansible.builtin.user:
    name: james18
    shell: /bin/zsh
    groups: developers
    expires: 1422403387

- name: Starting at Ansible 2.6, modify user, remove expiry time
  ansible.builtin.user:
    name: james18
    expires: -1

- name: Set maximum expiration date for password
  ansible.builtin.user:
    name: ram19
    password_expire_max: 10

- name: Set minimum expiration date for password
  ansible.builtin.user:
    name: pushkar15
    password_expire_min: 5

- name: Set number of warning days for password expiration
  ansible.builtin.user:
    name: jane157
    password_expire_warn: 30

- name: Set number of days after password expires until account is disabled
  ansible.builtin.user:
    name: jimholden2016
    password_expire_account_disable: 15

[1mRETURN VALUES:[0m

   append  Whether or not to append the user to groups.
        returned: When `state' is `present' and the user exists
        sample: true
        type: bool

   comment  Comment section from passwd file, usually the user name.
        returned: When user exists
        sample: Agent Smith
        type: str

   create_home  Whether or not to create the home directory.
        returned: When user does not exist and not check mode
        sample: true
        type: bool

   force   Whether or not a user account was forcibly deleted.
        returned: When `state' is `absent' and user exists
        sample: false
        type: bool

   group   Primary user group ID
        returned: When user exists
        sample: 1001
        type: int

   groups  List of groups of which the user is a member.
        returned: When `groups' is not empty and `state' is `present'
        sample: chrony,apache
        type: str

   home    Path to user's home directory.
        returned: When `state' is `present'
        sample: /home/asmith
        type: str

   move_home  Whether or not to move an existing home directory.
        returned: When `state' is `present' and user exists
        sample: false
        type: bool

   name    User account name.
        returned: always
        sample: asmith
        type: str

   password  Masked value of the password.
        returned: When `state' is `present' and `password' is not empty
        sample: NOT_LOGGING_PASSWORD
        type: str

   remove  Whether or not to remove the user account.
        returned: When `state' is `absent' and user exists
        sample: true
        type: bool

   shell   User login shell.
        returned: When `state' is `present'
        sample: /bin/bash
        type: str

   ssh_fingerprint  Fingerprint of generated SSH key.
        returned: When `generate_ssh_key' is `True'
        sample: 2048 SHA256:aYNHYcyVm87Igh0IMEDMbvW0QDlRQfE0aJugp684ko8 ansible-generated
          on host (RSA)
        type: str

   ssh_key_file  Path to generated SSH private key file.
        returned: When `generate_ssh_key' is `True'
        sample: /home/asmith/.ssh/id_rsa
        type: str

   ssh_public_key  Generated SSH public key file.
        returned: When `generate_ssh_key' is `True'
        sample: '''ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC95opt4SPEC06tOYsJQJIuN23BbLMGmYo8ysVZQc4h2DZE9ugbjWWGS1/pweUGjVstgzMkBEeBCByaEf/RJKNecKRPeGd2Bw9DCj/bn5Z6rGfNENKBmo
          618mUJBvdlEgea96QGjOwSB7/gmonduC7gsWDMNcOdSE3wJMTim4lddiBx4RgC9yXsJ6Tkz9BHD73MXPpT5ETnse+A3fw3IGVSjaueVnlUyUmOBf7fzmZbhlFVXf2Zi2rFTXqvbdGHKkzpw1U8eB8xFPP7y
          d5u1u0e6Acju/8aZ/l17IDFiLke5IzlqIMRTEbDwLNeO84YQKWTm9fODHzhYe0yvxqLiK07 ansible-generated
          on host''
        
          '
        type: str

   stderr  Standard error from running commands.
        returned: When stderr is returned by a command that is run
        sample: Group wheels does not exist
        type: str

   stdout  Standard output from running commands.
        returned: When standard output is returned by the command that is run
        sample: null
        type: str

   system  Whether or not the account is a system account.
        returned: When `system' is passed to the module and the account does not exist
        sample: true
        type: bool

   uid     User ID of the user account.
        returned: When `uid' is passed to the module
        sample: 1044
        type: int

