> MODULE [1mansible.builtin.package_facts[0m (/home/shezen/.local/lib/python3.12/site-packages/ansible/modules/package_facts.py)

  Return information about installed packages as facts.

[1mOPTIONS[0m (red indicates it is required):

   manager  The package manager(s) used by the system so we can query
            the package information. This is a list and can support
            multiple package managers per system, since version 2.8.
            The `portage' and `pkg' options were added in version 2.8.
            The `apk' option was added in version 2.11.
            The `pkg_info' option was added in version 2.13.
            Aliases were added in 2.18, to support using
            `manager={{ansible_facts['pkg_mgr']}}'
        choices:
          apk: Alpine Linux package manager
          apt: For DEB based distros, `python-apt' package must be installed on targeted
            hosts
          auto: Depending on `strategy', will match the first or all package managers provided,
            in order
          dnf: Alias to rpm
          dnf5: Alias to rpm
          openbsd_pkg: Alias to pkg_info
          pacman: Archlinux package manager/builder
          pkg: libpkg front end (FreeBSD)
          pkg5: Alias to pkg
          pkg_info: OpenBSD package manager
          pkgng: Alias to pkg
          portage: Handles ebuild packages, it requires the `qlist' utility, which is part
            of 'app-portage/portage-utils'
          rpm: For RPM based distros, requires RPM Python bindings, not installed by default
            on Suse or Fedora 41+ (python3-rpm)
          yum: Alias to rpm
          zypper: Alias to rpm
        default: [auto]
        elements: str
        type: list

   strategy  This option controls how the module queries the package
             managers on the system.
        choices:
          all: returns information for all supported and available package managers on the
            system.
          first: returns only information for the first supported package manager available.
        default: first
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

        [4mfacts:[0m
        description: Action returns an `ansible_facts' dictionary that will update existing
          host facts
        support: full

        [4mplatform:[0m
        description: Target OS/families that can be operated against
        platforms: posix
        support: N/A

[1mREQUIREMENTS:[0m  See details per package manager in the `manager'
        option.


[1mAUTHOR[0m: Matthew Jones (@matburt), Brian Coca (@bcoca), Adam Miller (@maxamillion)

[1mEXAMPLES:[0m
- name: Gather the package facts
  ansible.builtin.package_facts:
    manager: auto

- name: Print the package facts
  ansible.builtin.debug:
    var: ansible_facts.packages

- name: Check whether a package called foobar is installed
  ansible.builtin.debug:
    msg: "{{ ansible_facts.packages['foobar'] | length }} versions of foobar are installed!"
  when: "'foobar' in ansible_facts.packages"

[1mRETURN VALUES:[0m

   ansible_facts  Facts to add to ansible_facts.
        returned: always
        type: complex
        contains:

           packages  Maps the package name to a non-empty list of
                     dicts with package information.
                     Every dict in the list corresponds to one
                     installed version of the package.
                     The fields described below are present for all
                     package managers. Depending on the package
                     manager, there might be more fields for a
                     package.
          returned: when operating system level package manager is specified or auto detected
            manager
          sample: "{\n  \"packages\": {\n    \"kernel\": [\n      {\n        \"name\": \"kernel\",\n
            \       \"source\": \"rpm\",\n        \"version\": \"3.10.0\",\n        ...\n      },\n
            \     {\n        \"name\": \"kernel\",\n        \"source\": \"rpm\",\n        \"version\":
            \"3.10.0\",\n        ...\n      },\n      ...\n    ],\n    \"kernel-tools\": [\n
            \     {\n        \"name\": \"kernel-tools\",\n        \"source\": \"rpm\",\n        \"version\":
            \"3.10.0\",\n        ...\n      }\n    ],\n    ...\n  }\n}\n# Sample rpm\n{\n  \"packages\":
            {\n    \"kernel\": [\n      {\n        \"arch\": \"x86_64\",\n        \"epoch\":
            null,\n        \"name\": \"kernel\",\n        \"release\": \"514.26.2.el7\",\n        \"source\":
            \"rpm\",\n        \"version\": \"3.10.0\"\n      },\n      {\n        \"arch\":
            \"x86_64\",\n        \"epoch\": null,\n        \"name\": \"kernel\",\n        \"release\":
            \"514.16.1.el7\",\n        \"source\": \"rpm\",\n        \"version\": \"3.10.0\"\n
            \     },\n      {\n        \"arch\": \"x86_64\",\n        \"epoch\": null,\n        \"name\":
            \"kernel\",\n        \"release\": \"514.10.2.el7\",\n        \"source\": \"rpm\",\n
            \       \"version\": \"3.10.0\"\n      },\n      {\n        \"arch\": \"x86_64\",\n
            \       \"epoch\": null,\n        \"name\": \"kernel\",\n        \"release\": \"514.21.1.el7\",\n
            \       \"source\": \"rpm\",\n        \"version\": \"3.10.0\"\n      },\n      {\n
            \       \"arch\": \"x86_64\",\n        \"epoch\": null,\n        \"name\": \"kernel\",\n
            \       \"release\": \"693.2.2.el7\",\n        \"source\": \"rpm\",\n        \"version\":
            \"3.10.0\"\n      }\n    ],\n    \"kernel-tools\": [\n      {\n        \"arch\":
            \"x86_64\",\n        \"epoch\": null,\n        \"name\": \"kernel-tools\",\n        \"release\":
            \"693.2.2.el7\",\n        \"source\": \"rpm\",\n        \"version\": \"3.10.0\"\n
            \     }\n    ],\n    \"kernel-tools-libs\": [\n      {\n        \"arch\": \"x86_64\",\n
            \       \"epoch\": null,\n        \"name\": \"kernel-tools-libs\",\n        \"release\":
            \"693.2.2.el7\",\n        \"source\": \"rpm\",\n        \"version\": \"3.10.0\"\n
            \     }\n    ],\n  }\n}\n# Sample deb\n{\n  \"packages\": {\n    \"libbz2-1.0\":
            [\n      {\n        \"version\": \"1.0.6-5\",\n        \"source\": \"apt\",\n        \"arch\":
            \"amd64\",\n        \"name\": \"libbz2-1.0\"\n      }\n    ],\n    \"patch\": [\n
            \     {\n        \"version\": \"2.7.1-4ubuntu1\",\n        \"source\": \"apt\",\n
            \       \"arch\": \"amd64\",\n        \"name\": \"patch\"\n      }\n    ],\n  }\n}\n#
            Sample pkg_info\n{\n  \"packages\": {\n    \"curl\": [\n      {\n          \"name\":
            \"curl\",\n          \"source\": \"pkg_info\",\n          \"version\": \"7.79.0\"\n
            \     }\n    ],\n    \"intel-firmware\": [\n      {\n          \"name\": \"intel-firmware\",\n
            \         \"source\": \"pkg_info\",\n          \"version\": \"20210608v0\"\n      }\n
            \   ],\n  }\n}"
          type: dict
          contains:

             name  The package's name.
            returned: always
            type: str

             source  Where information on the package came from.
            returned: always
            type: str

             version  The package's version.
            returned: always
            type: str

