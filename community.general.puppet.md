> MODULE [1mcommunity.general.puppet[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/puppet.py)

  Runs `puppet' agent or apply in a reliable manner.

[1mOPTIONS[0m (red indicates it is required):

   certname  The name to use when handling certificates.
        default: null
        type: str

   confdir  Path to the directory containing the puppet.conf file.
        default: null
        type: str

   debug   Enable full debugging.
        default: false
        type: bool

   environment  Puppet environment to be used.
        default: null
        type: str

   environment_lang  The lang environment to use when running the
                     puppet agent.
                     The default value, `C', is supported on every
                     system, but can lead to encoding errors if UTF-8
                     is used in the output.
                     Use `C.UTF-8' or `en_US.UTF-8' or similar UTF-8
                     supporting locales in case of problems. You need
                     to make sure the selected locale is supported on
                     the system the puppet agent runs on.
                     Starting with community.general 9.1.0, you can
                     use the value `auto' and the module will try and
                     determine the best parseable locale to use.
        default: C
        type: str

   execute  Execute a specific piece of Puppet code.
            It has no effect with a puppetmaster.
        default: null
        type: str

   facter_basename  Basename of the facter output file.
        default: ansible
        type: str

   facts   A dict of values to pass in as persistent external facter
           facts.
        default: null
        type: dict

   logdest  Where the puppet logs should go, if puppet apply is being
            used.
            `all' will go to both `console' and `syslog'.
            `stdout' will be deprecated and replaced by `console'.
        choices: [all, stdout, syslog]
        default: stdout
        type: str

   manifest  Path to the manifest file to run puppet apply on.
        default: null
        type: str

   modulepath  Path to an alternate location for puppet modules.
        default: null
        type: str

   noop    Override puppet.conf noop mode.
           When `true', run Puppet agent with `--noop' switch set.
           When `false', run Puppet agent with `--no-noop' switch set.
           When unset (default), use default or puppet.conf value if
           defined.
        default: null
        type: bool

   puppetmaster  The hostname of the puppetmaster to contact.
        default: null
        type: str

   show_diff  Whether to print file changes details.
        default: false
        type: bool

   skip_tags  A list of puppet tags to be excluded.
        default: null
        elements: str
        type: list

   summarize  Whether to print a transaction summary.
        default: false
        type: bool

   tags    A list of puppet tags to be used.
        default: null
        elements: str
        type: list

   timeout  How long to wait for `puppet' to finish.
        default: 30m
        type: str

   use_srv_records  Toggles use_srv_records flag.
        default: null
        type: bool

   verbose  Print extra information.
        default: false
        type: bool

   waitforlock  The maximum amount of time `puppet' should wait for an
                already running `puppet' agent to finish before
                starting.
                If a number without unit is provided, it is assumed to
                be a number of seconds. Allowed units are `m' for
                minutes and `h' for hours.
        default: null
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

[1mREQUIREMENTS:[0m  puppet


[1mAUTHOR[0m: Monty Taylor (@emonty)

[1mEXAMPLES:[0m
- name: Run puppet agent and fail if anything goes wrong
  community.general.puppet:

- name: Run puppet and timeout in 5 minutes
  community.general.puppet:
    timeout: 5m

- name: Run puppet using a different environment
  community.general.puppet:
    environment: testing

- name: Run puppet using a specific certname
  community.general.puppet:
    certname: agent01.example.com

- name: Run puppet using a specific piece of Puppet code. Has no effect with a puppetmaster
  community.general.puppet:
    execute: include ::mymodule

- name: Run puppet using a specific tags
  community.general.puppet:
    tags:
      - update
      - nginx
    skip_tags:
      - service

- name: Wait 30 seconds for any current puppet runs to finish
  community.general.puppet:
    waitforlock: 30

- name: Wait 5 minutes for any current puppet runs to finish
  community.general.puppet:
    waitforlock: 5m

- name: Run puppet agent in noop mode
  community.general.puppet:
    noop: true

- name: Run a manifest with debug, log to both syslog and console, specify module path
  community.general.puppet:
    modulepath: /etc/puppet/modules:/opt/stack/puppet-modules:/usr/share/openstack-puppet/modules
    logdest: all
    manifest: /var/lib/example/puppet_step_config.pp

