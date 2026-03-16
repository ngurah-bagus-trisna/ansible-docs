> MODULE [1mansible.builtin.debconf[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/debconf.py)

  Configure a .deb package using debconf-set-selections.
  Or just query existing selections.

[1mOPTIONS[0m (red indicates it is required):

   [1mname[0m    Name of package to configure.
        aliases: [pkg]
        type: str

   question  A debconf configuration setting.
        aliases: [selection, setting]
        default: null
        type: str

   unseen  Do not set `seen' flag when pre-seeding.
        default: false
        type: bool

   value   Value to set the configuration to.
           After Ansible 2.17, `value' is of type `raw'.
        aliases: [answer]
        default: null
        type: raw

   vtype   The type of the value supplied.
           It is highly recommended to add `no_log=True' to task while
           specifying `vtype=password'.
           `seen' was added in Ansible 2.2.
           After Ansible 2.17, user can specify `value' as a list, if
           `vtype' is set as `multiselect'.
        choices: [boolean, error, multiselect, note, password, seen, select, string, text, title]
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in check_mode and return changed status prediction without modifying
          target, if not supported the action will be skipped.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: debian
        support: full

[1mNOTES:[0m
      * This module requires the command line debconf tools.
      * Several questions have to be answered (depending on the
        package). Use 'debconf-show <package>' on any Debian or
        derivative with the package installed to see
        questions/settings available.
      * Some distros will always record tasks involving the
        setting of passwords as changed. This is due to
        `debconf-get-selections' masking passwords.
      * It is highly recommended to add `no_log=True' to the
        task while handling sensitive information using this
        module.
      * The ansible.builtin.debconf module does not reconfigure
        packages, it just updates the debconf database. An
        additional step is needed (typically with `notify' if
        debconf makes a change) to reconfigure the package and
        apply the changes. `debconf' is extensively used for
        pre-seeding configuration prior to installation rather
        than modifying configurations. So, while
        `dpkg-reconfigure' does use debconf data, it is not
        always authoritative and you may need to check how your
        package is handled.
      * Also note `dpkg-reconfigure' is a 3-phase process. It
        invokes the control scripts from the
        `/var/lib/dpkg/info' directory with the `<package>.prerm
        reconfigure <version>', `<package>.config reconfigure
        <version>' and `<package>.postinst control <version>'
        arguments.
      * The main issue is that the `<package>.config
        reconfigure' step for many packages will first reset the
        debconf database (overriding changes made by this
        module) by checking the on-disk configuration. If this
        is the case for your package then `dpkg-reconfigure'
        will effectively ignore changes made by debconf.
      * However as `dpkg-reconfigure' only executes the
        `<package>.config' step if the file exists, it is
        possible to rename it to
        `/var/lib/dpkg/info/<package>.config.ignore' before
        executing `dpkg-reconfigure -f noninteractive <package>'
        and then restore it. This seems to be compliant with
        Debian policy for the .config file.

[1mREQUIREMENTS:[0m  debconf, debconf-utils


[1mAUTHOR[0m: Brian Coca (@bcoca)

[1mEXAMPLES:[0m
- name: Set default locale to fr_FR.UTF-8
  ansible.builtin.debconf:
    name: locales
    question: locales/default_environment_locale
    value: fr_FR.UTF-8
    vtype: select

- name: Set to generate locales
  ansible.builtin.debconf:
    name: locales
    question: locales/locales_to_be_generated
    value: en_US.UTF-8 UTF-8, fr_FR.UTF-8 UTF-8
    vtype: multiselect

- name: Accept oracle license
  ansible.builtin.debconf:
    name: oracle-java7-installer
    question: shared/accepted-oracle-license-v1-1
    value: 'true'
    vtype: select

- name: Specifying package you can register/return the list of questions and current values
  ansible.builtin.debconf:
    name: tzdata

- name: Pre-configure tripwire site passphrase
  ansible.builtin.debconf:
    name: tripwire
    question: tripwire/site-passphrase
    value: "{{ site_passphrase }}"
    vtype: password
  no_log: True

