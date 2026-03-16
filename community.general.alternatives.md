> MODULE [1mcommunity.general.alternatives[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/alternatives.py)

  Manages symbolic links using the `update-alternatives' tool.
  Useful when multiple programs are installed but provide similar
  functionality (for example, different editors).

[1mOPTIONS[0m (red indicates it is required):

   family  The family groups similar alternatives. This option is
           available only on RHEL-based distributions.
        default: null
        type: str

   link    The path to the symbolic link that should point to the real
           executable.
           This option is always required on RHEL-based distributions.
           On Debian-based distributions this option is required when
           the alternative `name' is unknown to the system.
        default: null
        type: path

   [1mname[0m    The generic name of the link.
        type: str

   path    The path to the real executable that the link should point
           to.
        default: null
        type: path

   priority  The priority of the alternative. If no priority is given
             for creation `50' is used as a fallback.
        default: null
        type: int

   state   `present' - install the alternative (if not already
           installed), but do not set it as the currently selected
           alternative for the group.
           `selected' - install the alternative (if not already
           installed), and set it as the currently selected
           alternative for the group.
           `auto' - install the alternative (if not already
           installed), and set the group to auto mode. Added in
           community.general 5.1.0.
           `absent' - removes the alternative. Added in
           community.general 5.1.0.
        choices: [present, selected, auto, absent]
        default: selected
        type: str

   subcommands  A list of subcommands.
                Each subcommand needs a name, a link and a path
                parameter.
                Subcommands are also named `slaves' or `followers',
                depending on the version of `alternatives'.
        aliases: [slaves]
        default: null
        elements: dict
        type: list
        suboptions:

           [1mlink[0m  The path to the symbolic link that should point to
                 the real subcommand executable.
          type: path

           [1mname[0m  The generic name of the subcommand.
          type: str

           [1mpath[0m  The path to the real executable that the subcommand
                 should point to.
          type: path

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: full

[1mREQUIREMENTS:[0m  update-alternatives


[1mAUTHOR[0m: Marius Rieder (@jiuka), David Wittman (@DavidWittman), Gabe Mulley (@mulby)

[1mEXAMPLES:[0m
- name: Correct java version selected
  community.general.alternatives:
    name: java
    path: /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/java

- name: Select java-11-openjdk.x86_64 family
  community.general.alternatives:
    name: java
    family: java-11-openjdk.x86_64
  when: ansible_os_family == 'RedHat'

- name: Alternatives link created
  community.general.alternatives:
    name: hadoop-conf
    link: /etc/hadoop/conf
    path: /etc/hadoop/conf.ansible

- name: Make java 32 bit an alternative with low priority
  community.general.alternatives:
    name: java
    path: /usr/lib/jvm/java-7-openjdk-i386/jre/bin/java
    priority: -10

- name: Install Python 3.5 but do not select it
  community.general.alternatives:
    name: python
    path: /usr/bin/python3.5
    link: /usr/bin/python
    state: present

- name: Install Python 3.5 and reset selection to auto
  community.general.alternatives:
    name: python
    path: /usr/bin/python3.5
    link: /usr/bin/python
    state: auto

- name: keytool is a subcommand of java
  community.general.alternatives:
    name: java
    link: /usr/bin/java
    path: /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/java
    subcommands:
      - name: keytool
        link: /usr/bin/keytool
        path: /usr/lib/jvm/java-7-openjdk-amd64/jre/bin/keytool

