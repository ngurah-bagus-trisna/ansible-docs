> MODULE [1mansible.posix.rhel_rpm_ostree[0m (/home/shezen/.ansible/collections/ansible_collections/ansible/posix/plugins/modules/rhel_rpm_ostree.py)

  Compatibility layer for using the "package" module for RHEL for Edge
  systems utilizing the RHEL System Roles.

[1mOPTIONS[0m (red indicates it is required):

   name    A package name or package specifier with version, like
           `name-1.0'.
           Comparison operators for package version are valid here
           `>', `<', `>=', `<='. Example - `name>=1.0'
           If a previous version is specified, the task also needs to
           turn `allow_downgrade' on. See the `allow_downgrade'
           documentation for caveats with downgrading packages.
           When using state=latest, this can be `'*'' which means run
           `yum -y update'.
           You can also pass a url or a local path to a rpm file
           (using state=present). To operate on several packages this
           can accept a comma separated string of packages or (as of
           2.0) a list of packages.
        aliases: [pkg]
        default: []
        elements: str
        type: list

   state   Whether to install (`present' or `installed', `latest'), or
           remove (`absent' or `removed') a package.
           `present' and `installed' will simply ensure that a desired
           package is installed.
           `latest' will update the specified package if it's not of
           the latest available version.
           `absent' and `removed' will remove the specified package.
           Default is `None', however in effect the default action is
           `present' unless the `autoremove' option is enabled for
           this module, then `absent' is inferred.
        choices: [absent, installed, latest, present, removed]
        default: null
        type: str

[1mNOTES:[0m
      * This module does not support installing or removing
        packages to/from an overlay as this is not supported by
        RHEL for Edge, packages needed should be defined in the
        osbuild Blueprint and provided to Image Builder at build
        time. This module exists only for `package' module
        compatibility.

[1mREQUIREMENTS:[0m  rpm-ostree


[1mAUTHOR[0m: Adam Miller (@maxamillion)

[1mMETADATA[0m:           metadata_version: '1.1'
          status:
          - preview
          supported_by: community

[1mEXAMPLES:[0m
- name: Ensure htop and ansible are installed on rpm-ostree based RHEL
  ansible.posix.rhel_rpm_ostree:
    name:
      - htop
      - ansible
    state: present

[1mRETURN VALUES:[0m

   msg     status of rpm transaction
        returned: always
        sample: No changes made.
        type: str

