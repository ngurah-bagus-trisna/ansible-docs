> MODULE [1mansible.builtin.dnf5[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/dnf5.py)

  Installs, upgrade, removes, and lists packages and groups with the
  [4mdnf5[0m package manager.
  WARNING: The [4mdnf5[0m package manager is still under development
  and not all features that the existing ansible.builtin.dnf module
  provides are implemented in ansible.builtin.dnf5, please consult
  specific options for more information.

[1mOPTIONS[0m (red indicates it is required):

   allow_downgrade  Specify if the named package and version is
                    allowed to downgrade a maybe already installed
                    higher version of that package. Note that setting
                    `allow_downgrade=true' can make this module behave
                    in a non-idempotent way. The task could end up
                    with a set of packages that does not match the
                    complete list of specified packages to install
                    (because dependencies between the downgraded
                    package and others can cause changes to the
                    packages which were in the earlier transaction).
                    Since this feature is not provided by `dnf5'
                    itself but by ansible.builtin.dnf5 module, using
                    this in combination with wildcard characters in
                    `name' may result in an unexpected results.
        default: 'no'
        type: bool

   allowerasing  If `true' it allows  erasing  of  installed  packages
                 to resolve dependencies.
        default: 'no'
        type: bool

   auto_install_module_deps  Automatically install dependencies
                             required to run this module.
        default: true
        type: bool

   autoremove  If `true', removes all "leaf" packages from the system
               that were originally installed as dependencies of
               user-installed packages but which are no longer
               required by any such package. Should be used alone or
               when `state=absent'.
        default: 'no'
        type: bool

   best    When set to `true', either use a package with the highest
           version available or fail.
           When set to `false', if the latest version cannot be
           installed go with the lower version.
           Default is set by the operating system distribution.
        default: null
        type: bool

   bugfix  If set to `true', and `state=latest' then only installs
           updates that have been marked bugfix related.
           Note that, similar to `dnf upgrade-minimal', this filter
           applies to dependencies as well.
        default: 'no'
        type: bool

   cacheonly  Tells dnf to run entirely from system cache; does not
              download or update metadata.
        default: 'no'
        type: bool

   conf_file  The remote dnf configuration file to use for the
              transaction.
        default: null
        type: str

   disable_excludes  Disable the excludes defined in DNF config files.
                     If set to `all', disables all excludes.
                     If set to `main', disable excludes defined in
                     `[main]' in `dnf.conf'.
                     If set to `repoid', disable excludes defined for
                     given repo id.
        default: null
        type: str

   disable_gpg_check  Whether to disable the GPG checking of
                      signatures of packages being installed. Has an
                      effect only if `state' is `present' or `latest'.
                      This setting affects packages installed from a
                      repository as well as "local" packages installed
                      from the filesystem or a URL.
        default: 'no'
        type: bool

   disable_plugin  [4mPlugin[0m name to disable for the
                   install/update operation. The disabled plugins will
                   not persist beyond the transaction.
                   `disable_plugin' takes precedence in case a plugin
                   is listed in both `enable_plugin' and
                   `disable_plugin'.
                   Requires python3-libdnf5 5.2.0.0+.
        default: []
        elements: str
        type: list

   disablerepo  [4mRepoid[0m of repositories to disable for the
                install/update operation. These repos will not persist
                beyond the transaction. When specifying multiple
                repos, separate them with a `,'.
        default: []
        elements: str
        type: list

   download_dir  Specifies an alternate directory to store packages.
                 Has an effect only if `download_only' is specified.
        default: null
        type: str

   download_only  Only download the packages, do not install them.
        default: 'no'
        type: bool

   enable_plugin  [4mPlugin[0m name to enable for the install/update
                  operation. The enabled plugin will not persist
                  beyond the transaction.
                  `disable_plugin' takes precedence in case a plugin
                  is listed in both `enable_plugin' and
                  `disable_plugin'.
                  Requires python3-libdnf5 5.2.0.0+.
        default: []
        elements: str
        type: list

   enablerepo  [4mRepoid[0m of repositories to enable for the
               install/update operation. These repos will not persist
               beyond the transaction. When specifying multiple repos,
               separate them with a `,'.
        default: []
        elements: str
        type: list

   exclude  Package name(s) to exclude when `state=present' or
            `state=latest'. This can be a list or a comma separated
            string.
        default: []
        elements: str
        type: list

   install_weak_deps  Will also install all packages linked by a weak
                      dependency relation.
        default: 'yes'
        type: bool

   installroot  Specifies an alternative installroot, relative to
                which all packages will be installed.
        default: /
        type: str

   list    Various (non-idempotent) commands for usage with
           `/usr/bin/ansible' and [4mnot[0m playbooks. Use
           ansible.builtin.package_facts instead of the `list'
           argument as a best practice.
        default: null
        type: str

   lock_timeout  This is currently a no-op as dnf5 does not provide an
                 option to configure it.
                 Amount of time to wait for the dnf lockfile to be
                 freed.
        default: 30
        type: int

   name    A package name or package specifier with version, like
           `name-1.0'. When using `state=latest', this can be `*'
           which means run: `dnf -y update'. You can also pass a url
           or a local path to an rpm file. To operate on several
           packages this can accept a comma separated string of
           packages or a list of packages.
           Comparison operators for package version are valid here
           `>', `<', `>=', `<='. Example - `name >= 1.0'. Spaces
           around the operator are required.
           You can also pass an absolute path for a binary which is
           provided by the package to install. See examples for more
           information.
        aliases: [pkg]
        default: []
        elements: str
        type: list

   nobest  This is the opposite of the `best' option kept for
           backwards compatibility.
           Since ansible-core 2.17 the default value is set by the
           operating system distribution.
        default: null
        type: bool

   releasever  Specifies an alternative release from which all
               packages will be installed.
        default: null
        type: str

   security  If set to `true', and `state=latest' then only installs
             updates that have been marked security related.
             Note that, similar to `dnf upgrade-minimal', this filter
             applies to dependencies as well.
        default: 'no'
        type: bool

   skip_broken  Skip all unavailable packages or packages with broken
                dependencies without raising an error. Equivalent to
                passing the `--skip-broken' option.
        default: 'no'
        type: bool

   sslverify  Disables SSL validation of the repository server for
              this transaction.
              This should be set to `false' if one of the configured
              repositories is using an untrusted or self-signed
              certificate.
        default: 'yes'
        type: bool

   state   Whether to install (`present', `latest'), or remove
           (`absent') a package.
           Default is `None', however in effect the default action is
           `present' unless the `autoremove=true', then `absent' is
           inferred.
        choices: [absent, present, installed, removed, latest]
        default: null
        type: str

   update_cache  Force dnf to check if cache is out of date and
                 redownload if needed. Has an effect only if
                 `state=present' or `state=latest'.
        aliases: [expire-cache]
        default: 'no'
        type: bool

   update_only  When using latest, only update installed packages. Do
                not install packages.
                Has an effect only if `state=present' or
                `state=latest'.
        default: 'no'
        type: bool

   validate_certs  This is effectively a no-op in the dnf5 module as
                   dnf5 itself handles downloading a https url as the
                   source of the rpm, but is an accepted parameter for
                   feature parity/compatibility with the
                   ansible.builtin.dnf module.
        default: 'yes'
        type: bool

[1mATTRIBUTES:[0m

        [4maction:[0m
        description: Indicates this has a corresponding action plugin so some parts of the
          options can be executed on the controller
        details: dnf5 has 2 action plugins that use it under the hood, ansible.builtin.dnf
          and ansible.builtin.package.
        support: partial

        [4masync:[0m
        description: Supports being used with the `async' keyword
        support: none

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
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          check_mode), when in diff mode
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: rhel
        support: N/A

[1mNOTES:[0m
      * If the interpreter can't import `python3-libdnf5' the
        module will check for it in system-owned interpreters as
        well. If the dependency can't be found, depending on the
        value of `auto_install_module_deps' the module will
        attempt to install it. If the dependency is found or
        installed, the module will be respawned under the
        correct interpreter.

[1mREQUIREMENTS:[0m  python3-libdnf5


[1mAUTHOR[0m: Ansible Core Team

[1mEXAMPLES:[0m
- name: Install the latest version of Apache
  ansible.builtin.dnf5:
    name: httpd
    state: latest

- name: Install Apache >= 2.4
  ansible.builtin.dnf5:
    name: httpd >= 2.4
    state: present

- name: Install the latest version of Apache and MariaDB
  ansible.builtin.dnf5:
    name:
      - httpd
      - mariadb-server
    state: latest

- name: Remove the Apache package
  ansible.builtin.dnf5:
    name: httpd
    state: absent

- name: Install the latest version of Apache from the testing repo
  ansible.builtin.dnf5:
    name: httpd
    enablerepo: testing
    state: present

- name: Upgrade all packages
  ansible.builtin.dnf5:
    name: "*"
    state: latest

- name: Update the webserver, depending on which is installed on the system. Do not install the other one
  ansible.builtin.dnf5:
    name:
      - httpd
      - nginx
    state: latest
    update_only: yes

- name: Install the nginx rpm from a remote repo
  ansible.builtin.dnf5:
    name: 'http://nginx.org/packages/centos/6/noarch/RPMS/nginx-release-centos-6-0.el6.ngx.noarch.rpm'
    state: present

- name: Install nginx rpm from a local file
  ansible.builtin.dnf5:
    name: /usr/local/src/nginx-release-centos-6-0.el6.ngx.noarch.rpm
    state: present

- name: Install Package based upon the file it provides
  ansible.builtin.dnf5:
    name: /usr/bin/cowsay
    state: present

- name: Install the 'Development tools' package group
  ansible.builtin.dnf5:
    name: '@Development tools'
    state: present

- name: Autoremove unneeded packages installed as dependencies
  ansible.builtin.dnf5:
    autoremove: yes

- name: Uninstall httpd but keep its dependencies
  ansible.builtin.dnf5:
    name: httpd
    state: absent
    autoremove: no

[1mRETURN VALUES:[0m

   failures  A list of the dnf transaction failures
        returned: failure
        sample: [Argument 'lsof' matches only excluded packages.]
        type: list

   msg     Additional information about the result
        returned: always
        sample: Nothing to do
        type: str

   rc      For compatibility, 0 for success, 1 for failure
        returned: always
        sample: 0
        type: int

   results  A list of the dnf transaction results
        returned: success
        sample: ['Installed: lsof-4.94.0-4.fc37.x86_64']
        type: list

