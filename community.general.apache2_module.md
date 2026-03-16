> MODULE [1mcommunity.general.apache2_module[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/apache2_module.py)

  Enables or disables a specified module of the Apache2 webserver.

[1mOPTIONS[0m (red indicates it is required):

   force   Force disabling of default modules and override Debian
           warnings.
        default: false
        type: bool

   identifier  Identifier of the module as listed by `apache2ctl -M'.
               This is optional and usually determined automatically
               by the common convention of appending `_module' to
               `name' as well as custom exception for popular modules.
        default: null
        type: str

   ignore_configcheck  Ignore configuration checks about inconsistent
                       module configuration. Especially for mpm_*
                       modules.
        default: false
        type: bool

   [1mname[0m    Name of the module to enable/disable as given to
           `a2enmod'/`a2dismod'.
        type: str

   state   Desired state of the module.
        choices: [present, absent]
        default: present
        type: str

   warn_mpm_absent  Control the behavior of the warning process for
                    MPM modules.
        default: true
        type: bool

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
      * This does not work on RedHat-based distributions. It
        does work on Debian- and SuSE-based distributions.
        Whether it works on others depend on whether the
        `a2enmod' and `a2dismod' tools are available or not.

[1mREQUIREMENTS:[0m  a2enmod, a2dismod


[1mAUTHOR[0m: Christian Berendt (@berendt), Ralf Hertel (@n0trax), Robin Roth (@robinro)

[1mEXAMPLES:[0m
- name: Enable the Apache2 module wsgi
  community.general.apache2_module:
    state: present
    name: wsgi

- name: Disables the Apache2 module wsgi
  community.general.apache2_module:
    state: absent
    name: wsgi

- name: Disable default modules for Debian
  community.general.apache2_module:
    state: absent
    name: autoindex
    force: true

- name: Disable mpm_worker and ignore warnings about missing mpm module
  community.general.apache2_module:
    state: absent
    name: mpm_worker
    ignore_configcheck: true

- name: Disable mpm_event, enable mpm_prefork and ignore warnings about missing mpm module
  community.general.apache2_module:
    name: "{{ item.module }}"
    state: "{{ item.state }}"
    warn_mpm_absent: false
    ignore_configcheck: true
  loop:
    - module: mpm_event
      state: absent
    - module: mpm_prefork
      state: present

- name: Enable dump_io module, which is identified as dumpio_module inside apache2
  community.general.apache2_module:
    state: present
    name: dump_io
    identifier: dumpio_module

[1mRETURN VALUES:[0m

   rc      Return code of underlying command.
        returned: failed
        type: int

   result  Message about action taken.
        returned: always
        type: str

   stderr  The stderr of underlying command.
        returned: failed
        type: str

   stdout  The stdout of underlying command.
        returned: failed
        type: str

   warnings  List of warning messages.
        returned: when needed
        type: list

