> MODULE [1mcommunity.general.cpanm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/cpanm.py)

  Manage Perl library dependencies using cpanminus.

[1mOPTIONS[0m (red indicates it is required):

   executable  Override the path to the cpanm executable.
        default: null
        type: path

   from_path  The local directory or `tar.gz' file to install from.
        default: null
        type: path

   install_recommendations  If `true', installs dependencies declared
                            as recommends per META spec.
                            If `false', it ensures the dependencies
                            declared as recommends are not installed,
                            overriding any decision made earlier in
                            `PERL_CPANM_OPT'.
                            If parameter is not set, `cpanm' will use
                            its existing defaults.
                            When these dependencies fail to install,
                            cpanm continues the installation, since
                            they are just recommendation.
        default: null
        type: bool

   install_suggestions  If `true', installs dependencies declared as
                        suggests per META spec.
                        If `false', it ensures the dependencies
                        declared as suggests are not installed,
                        overriding any decision made earlier in
                        `PERL_CPANM_OPT'.
                        If parameter is not set, `cpanm' will use its
                        existing defaults.
                        When these dependencies fail to install, cpanm
                        continues the installation, since they are
                        just suggestion.
        default: null
        type: bool

   installdeps  Only install dependencies.
        default: false
        type: bool

   locallib  Specify the install base to install modules.
        default: null
        type: path

   mirror  Specifies the base URL for the CPAN mirror to use.
        default: null
        type: str

   mirror_only  Use the mirror's index file instead of the CPAN Meta
                DB.
        default: false
        type: bool

   mode    Controls the module behavior. See notes below for more
           details.
           The default changed from `compatibility' to `new' in
           community.general 9.0.0.
        choices: [compatibility, new]
        default: new
        type: str

   name    The Perl library to install. Valid values change according
           to the `mode', see notes for more details.
           Note that for installing from a local path the parameter
           `from_path' should be used.
        aliases: [pkg]
        default: null
        type: str

   name_check  When `mode=new', this parameter can be used to check if
               there is a module `name' installed (at `version', when
               specified).
        default: null
        type: str

   notest  Do not run unit tests.
        default: false
        type: bool

   version  Version specification for the perl module. When `mode' is
            `new', `cpanm' version operators are accepted.
        default: null
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mNOTES:[0m
      * Please note that
        http://search.cpan.org/dist/App-cpanminus/bin/cpanm,
        cpanm must be installed on the remote host.
      * This module now comes with a choice of execution `mode':
        `compatibility' or `new'.
      * `mode=compatibility': When using `compatibility' mode,
        the module will keep backward compatibility. This was
        the default mode before community.general 9.0.0. `name'
        must be either a module name or a distribution file. If
        the perl module given by `name' is installed (at the
        exact `version' when specified), then nothing happens.
        Otherwise, it will be installed using the `cpanm'
        executable. `name' cannot be an URL, or a git URL.
        `cpanm' version specifiers do not work in this mode.
      * `mode=new': When using `new' mode, the module will
        behave differently. The `name' parameter may refer to a
        module name, a distribution file, a HTTP URL or a git
        repository URL as described in `cpanminus'
        documentation. `cpanm' version specifiers are
        recognized. This is the default mode from
        community.general 9.0.0 onwards.

[1mSEE ALSO:[0m
      * `cpanm' command manual page
           Manual page for the command.
           https://metacpan.org/dist/App-cpanminus/view/bin/cpanm

[1mAUTHOR[0m: Franck Cuny (@fcuny), Alexei Znamensky (@russoz)

[1mEXAMPLES:[0m
- name: Install Dancer perl package
  community.general.cpanm:
    name: Dancer

- name: Install version 0.99_05 of the Plack perl package
  community.general.cpanm:
    name: MIYAGAWA/Plack-0.99_05.tar.gz

- name: Install Dancer into the specified locallib
  community.general.cpanm:
    name: Dancer
    locallib: /srv/webapps/my_app/extlib

- name: Install perl dependencies from local directory
  community.general.cpanm:
    from_path: /srv/webapps/my_app/src/

- name: Install Dancer perl package without running the unit tests in indicated locallib
  community.general.cpanm:
    name: Dancer
    notest: true
    locallib: /srv/webapps/my_app/extlib

- name: Install Dancer perl package from a specific mirror
  community.general.cpanm:
    name: Dancer
    mirror: 'http://cpan.cpantesters.org/'

- name: Install Dancer perl package into the system root path
  become: true
  community.general.cpanm:
    name: Dancer

- name: Install Dancer if it is not already installed OR the installed version is older than version 1.0
  community.general.cpanm:
    name: Dancer
    version: '1.0'

[1mRETURN VALUES:[0m

   cpanm_version  Version of CPANMinus.
        returned: always
        sample: '1.7047'
        type: str

