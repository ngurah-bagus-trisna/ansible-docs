> MODULE [1mcommunity.general.sudoers[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sudoers.py)

  This module allows for the manipulation of sudoers files.

[1mOPTIONS[0m (red indicates it is required):

   commands  The commands allowed by the sudoers rule.
             Multiple can be added by passing a list of commands.
             Use `ALL' for all commands.
        default: null
        elements: str
        type: list

   group   The name of the group for the sudoers rule.
           This option cannot be used in conjunction with `user'.
        default: null
        type: str

   host    Specify the host the rule is for.
        default: ALL
        type: str

   [1mname[0m    The name of the sudoers rule.
           This will be used for the filename for the sudoers file
           managed by this rule.
        type: str

   noexec  Whether a command is prevented to run further commands
           itself.
        default: false
        type: bool

   nopassword  Whether a password is required when command is run with
               sudo.
        default: true
        type: bool

   runas   Specify the target user the command(s) will run as.
        default: null
        type: str

   setenv  Whether to allow keeping the environment when command is
           run with sudo.
        default: false
        type: bool

   state   Whether the rule should exist or not.
        choices: [present, absent]
        default: present
        type: str

   sudoers_path  The path which sudoers config files will be managed
                 in.
        default: /etc/sudoers.d
        type: str

   user    The name of the user for the sudoers rule.
           This option cannot be used in conjunction with `group'.
        default: null
        type: str

   validation  If `absent', the sudoers rule will be added without
               validation.
               If `detect' and visudo is available, then the sudoers
               rule will be validated by visudo.
               If `required', visudo must be available to validate the
               sudoers rule.
        choices: [absent, detect, required]
        default: detect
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

[1mAUTHOR[0m: Jon Ellis (@JonEllis) <ellis.jp@gmail.com>

[1mEXAMPLES:[0m
- name: Allow the backup user to sudo /usr/local/bin/backup
  community.general.sudoers:
    name: allow-backup
    state: present
    user: backup
    commands: /usr/local/bin/backup

- name: Allow the bob user to run any commands as alice with sudo -u alice
  community.general.sudoers:
    name: bob-do-as-alice
    state: present
    user: bob
    runas: alice
    commands: ALL

- name: >-
    Allow the monitoring group to run sudo /usr/local/bin/gather-app-metrics
    without requiring a password on the host called webserver
  community.general.sudoers:
    name: monitor-app
    group: monitoring
    host: webserver
    commands: /usr/local/bin/gather-app-metrics

- name: >-
    Allow the alice user to run sudo /bin/systemctl restart my-service or
    sudo /bin/systemctl reload my-service, but a password is required
  community.general.sudoers:
    name: alice-service
    user: alice
    commands:
      - /bin/systemctl restart my-service
      - /bin/systemctl reload my-service
    nopassword: false

- name: Revoke the previous sudo grants given to the alice user
  community.general.sudoers:
    name: alice-service
    state: absent

- name: Allow alice to sudo /usr/local/bin/upload and keep env variables
  community.general.sudoers:
    name: allow-alice-upload
    user: alice
    commands: /usr/local/bin/upload
    setenv: true

- name: >-
    Allow alice to sudo /usr/bin/less but prevent less from
    running further commands itself
  community.general.sudoers:
    name: allow-alice-restricted-less
    user: alice
    commands: /usr/bin/less
    noexec: true

