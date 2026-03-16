> MODULE [1mansible.builtin.package[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/package.py)

  This modules manages packages on a target without specifying a
  package manager module (like ansible.builtin.dnf,
  ansible.builtin.apt, ...). It is convenient to use in an
  heterogeneous environment of machines without having to create a
  specific task for each package manager. ansible.builtin.package
  calls behind the module for the package manager used by the
  operating system discovered by the module ansible.builtin.setup.  If
  ansible.builtin.setup was not yet run, ansible.builtin.package will
  run it.
  This module acts as a proxy to the underlying package manager
  module. While all arguments will be passed to the underlying module,
  not all modules support the same arguments. This documentation only
  covers the minimum intersection of module arguments that all
  packaging modules support.
  For Windows targets, use the ansible.windows.win_package module
  instead.

[1m  * note:[0m This module has a corresponding action plugin.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Package name, or package specifier with version.
           Syntax varies with package manager. For example `name-1.0'
           or `name=1.0'.
           Package names also vary with package manager; this module
           will not "translate" them per distribution. For example
           `libyaml-dev', `libyaml-devel'.
           To operate on several packages this can accept a comma
           separated string of packages or a list of packages,
           depending on the underlying package manager.

   [1mstate[0m   Whether to install (`present'), or remove (`absent') a
           package.
           You can use other states like `latest' ONLY if they are
           supported by the underlying package module(s) executed.

   use     The required package manager module to use (`dnf', `apt',
           and so on). The default `auto' will use existing facts or
           try to auto-detect it.
           You should only use this field if the automatic selection
           is not working for some reason.
           Since version 2.17 you can use the `ansible_package_use'
           variable to override the automatic detection, but this
           option still takes precedence.
        default: auto

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        support: full

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: full

        [4mbypass_host_loop:[0m
        description:
        - Forces a 'global' task that does not execute per host, this bypasses per host templating
          and serial, throttle and other loop considerations
        - Conditionals will work as if `run_once' is being used, variables used will be from
          the first available host
        - This action will not work normally outside of lockstep strategies
        support: none

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        details: support depends on the underlying plugin invoked
        support: N/A

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        details: support depends on the underlying plugin invoked
        support: N/A

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        details: The support depends on the availability for the specific plugin for each
          platform and if fact gathering is able to detect it
        platforms: all
        support: N/A

[1mNOTES:[0m
      * While ansible.builtin.package abstracts package managers
        to ease dealing with multiple distributions, package
        name often differs for the same software.

[1mREQUIREMENTS:[0m  Whatever is required for the package plugins
        specific for each system.


[1mAUTHOR[0m: Ansible Core Team

[1mEXAMPLES:[0m
- name: Install ntpdate
  ansible.builtin.package:
    name: ntpdate
    state: present

# This uses a variable as this changes per distribution.
- name: Remove the apache package
  ansible.builtin.package:
    name: "{{ apache }}"
    state: absent

- name: Install the latest version of Apache and MariaDB
  ansible.builtin.package:
    name:
      - httpd
      - mariadb-server
    state: latest

- name: Use the dnf package manager to install httpd
  ansible.builtin.package:
    name: httpd
    state: present
    use: dnf

