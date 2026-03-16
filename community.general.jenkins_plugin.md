> MODULE [1mcommunity.general.jenkins_plugin[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jenkins_plugin.py)

  Ansible module which helps to manage Jenkins plugins.

[1mOPTIONS[0m (red indicates it is required):

   attributes  The attributes the resulting filesystem object should
               have.
               To get supported flags look at the man page for
               `chattr' on the target system.
               This string should contain the attributes in the same
               order as the one displayed by `lsattr'.
               The `=' operator is assumed as default, otherwise `+'
               or `-' operators need to be included in the string.
        aliases: [attr]
        default: null
        type: str

   client_cert  PEM formatted certificate chain file to be used for
                SSL client authentication.
                This file can also include the key as well, and if the
                key is included, `client_key' is not required.
        default: null
        type: path

   client_key  PEM formatted file that contains your private key to be
               used for SSL client authentication.
               If `client_cert' contains both the certificate and key,
               this option is not required.
        default: null
        type: path

   force   If `yes' do not get a cached copy.
        default: false
        type: bool

   force_basic_auth  Credentials specified with `url_username' and
                     `url_password' should be passed in HTTP Header.
        default: false
        type: bool

   group   GID or name of the Jenkins group on the OS.
        default: jenkins
        type: str

   http_agent  Header to identify as, generally appears in web server
               logs.
        default: ansible-httpget
        type: str

   jenkins_home  Home directory of the Jenkins user.
        default: /var/lib/jenkins
        type: path

   latest_plugins_url_segments  Path inside the `updates_url' to get
                                latest plugins from.
        default: [latest]
        elements: str
        type: list

   mode    File mode applied on versioned plugins.
        default: '0644'
        type: raw

   [1mname[0m    Plugin name.
        type: str

   owner   UID or name of the Jenkins user on the OS.
        default: jenkins
        type: str

   selevel  The level part of the SELinux filesystem object context.
            This is the MLS/MCS attribute, sometimes known as the
            `range'.
            When set to `_default', it will use the `level' portion of
            the policy if available.
        default: null
        type: str

   serole  The role part of the SELinux filesystem object context.
           When set to `_default', it will use the `role' portion of
           the policy if available.
        default: null
        type: str

   setype  The type part of the SELinux filesystem object context.
           When set to `_default', it will use the `type' portion of
           the policy if available.
        default: null
        type: str

   seuser  The user part of the SELinux filesystem object context.
           By default it uses the `system' policy, where applicable.
           When set to `_default', it will use the `user' portion of
           the policy if available.
        default: null
        type: str

   state   Desired plugin state.
           If set to `latest', the check for new version will be
           performed every time. This is suitable to keep the plugin
           up-to-date.
        choices: [absent, present, pinned, unpinned, enabled, disabled, latest]
        default: present
        type: str

   timeout  Server connection timeout in secs.
        default: 30
        type: int

   unsafe_writes  Influence when to use atomic operation to prevent
                  data corruption or inconsistent reads from the
                  target filesystem object.
                  By default this module uses atomic operations to
                  prevent data corruption or inconsistent reads from
                  the target filesystem objects, but sometimes systems
                  are configured or just broken in ways that prevent
                  this. One example is docker mounted filesystem
                  objects, which cannot be updated atomically from
                  inside the container and can only be written in an
                  unsafe manner.
                  This option allows Ansible to fall back to unsafe
                  methods of updating filesystem objects when atomic
                  operations fail (however, it doesn't force Ansible
                  to perform unsafe writes).
                  IMPORTANT! Unsafe writes are subject to race
                  conditions and can lead to data corruption.
        default: false
        type: bool

   update_json_url_segment  A list of URL segment(s) to retrieve the
                            update center JSON file from.
        default: [update-center.json, updates/update-center.json]
        elements: str
        type: list

   updates_expiration  Number of seconds after which a new copy of the
                       `update-center.json' file is downloaded. This
                       is used to avoid the need to download the
                       plugin to calculate its checksum when
                       `state=latest' is specified.
                       Set it to `0' if no cache file should be used.
                       In that case, the plugin file will always be
                       downloaded to calculate its checksum when
                       `state=latest' is specified.
        default: 86400
        type: int

   updates_url  A list of base URL(s) to retrieve
                `update-center.json', and direct plugin files from.
                This can be a list since community.general 3.3.0.
        default: ['https://updates.jenkins.io', 'http://mirrors.jenkins.io']
        elements: str
        type: list

   url     URL of the Jenkins server.
        default: http://localhost:8080
        type: str

   url_password  The password for use in HTTP basic authentication.
                 If the `url_username' parameter is not specified, the
                 `url_password' parameter will not be used.
        default: null
        type: str

   url_username  The username for use in HTTP basic authentication.
                 This parameter can be used without `url_password' for
                 sites that allow empty passwords.
        default: null
        type: str

   use_gssapi  Use GSSAPI to perform the authentication, typically
               this is for Kerberos or Kerberos through Negotiate
               authentication.
               Requires the Python library gssapi
               <https://github.com/pythongssapi/python-gssapi> to be
               installed.
               Credentials for GSSAPI can be specified with
               `url_username'/`url_password' or with the GSSAPI env
               var `KRB5CCNAME' that specified a custom Kerberos
               credential cache.
               NTLM authentication is [1mnot[0m supported even if
               the GSSAPI mech for NTLM has been installed.
        default: false
        type: bool

   use_proxy  If `no', it will not use a proxy, even if one is defined
              in an environment variable on the target hosts.
        default: true
        type: bool

   validate_certs  If `no', SSL certificates will not be validated.
                   This should only be used on personally controlled
                   sites using self-signed certificates.
        default: true
        type: bool

   version  Plugin version number.
            If this option is specified, all plugin dependencies must
            be installed manually.
            It might take longer to verify that the correct version is
            installed. This is especially true if a specific version
            number is specified.
            Quote the version to prevent the value to be interpreted
            as float. For example if `1.20' would be unquoted, it
            would become `1.2'.
        default: null
        type: str

   versioned_plugins_url_segments  Path inside the `updates_url' to
                                   get specific version of plugins
                                   from.
        default: [download/plugins, plugins]
        elements: str
        type: list

   with_dependencies  Defines whether to install plugin dependencies.
                      This option takes effect only if the `version'
                      is not defined.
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
      * Plugin installation should be run under root or the same
        user which owns the plugin files on the disk. Only if
        the plugin is not installed yet and no version is
        specified, the API installation is performed which
        requires only the Web UI credentials.
      * It is necessary to notify the handler or call the
        ansible.builtin.service module to restart the Jenkins
        service after a new plugin was installed.
      * Pinning works only if the plugin is installed and
        Jenkins service was successfully restarted after the
        plugin installation.
      * It is not possible to run the module remotely by
        changing the `url' parameter to point to the Jenkins
        server. The module must be used on the host where
        Jenkins runs as it needs direct access to the plugin
        files.

[1mAUTHOR[0m: Jiri Tyr (@jtyr)

[1mEXAMPLES:[0m
- name: Install plugin
  community.general.jenkins_plugin:
    name: build-pipeline-plugin

- name: Install plugin without its dependencies
  community.general.jenkins_plugin:
    name: build-pipeline-plugin
    with_dependencies: false

- name: Make sure the plugin is always up-to-date
  community.general.jenkins_plugin:
    name: token-macro
    state: latest

- name: Install specific version of the plugin
  community.general.jenkins_plugin:
    name: token-macro
    version: "1.15"

- name: Pin the plugin
  community.general.jenkins_plugin:
    name: token-macro
    state: pinned

- name: Unpin the plugin
  community.general.jenkins_plugin:
    name: token-macro
    state: unpinned

- name: Enable the plugin
  community.general.jenkins_plugin:
    name: token-macro
    state: enabled

- name: Disable the plugin
  community.general.jenkins_plugin:
    name: token-macro
    state: disabled

- name: Uninstall plugin
  community.general.jenkins_plugin:
    name: build-pipeline-plugin
    state: absent

#
# Example of how to authenticate
#
- name: Install plugin
  community.general.jenkins_plugin:
    name: build-pipeline-plugin
    url_username: admin
    url_password: p4ssw0rd
    url: http://localhost:8888

#
# Example of how to authenticate with serverless deployment
#
- name: Update plugins on ECS Fargate Jenkins instance
  community.general.jenkins_plugin:
    # plugin name and version
    name: ws-cleanup
    version: '0.45'
    # Jenkins home path mounted on ec2-helper VM (example)
    jenkins_home: "/mnt/{{ jenkins_instance }}"
    # matching the UID/GID to one in official Jenkins image
    owner: 1000
    group: 1000
    # Jenkins instance URL and admin credentials
    url: "https://{{ jenkins_instance }}.com/"
    url_username: admin
    url_password: p4ssw0rd
  # make module work from EC2 which has local access
  # to EFS mount as well as Jenkins URL
  delegate_to: ec2-helper
  vars:
    jenkins_instance: foobar

#
# Example of a Play which handles Jenkins restarts during the state changes
#
- name: Jenkins Master play
  hosts: jenkins-master
  vars:
    my_jenkins_plugins:
      token-macro:
        enabled: true
      build-pipeline-plugin:
        version: "1.4.9"
        pinned: false
        enabled: true
  tasks:
    - name: Install plugins without a specific version
      community.general.jenkins_plugin:
        name: "{{ item.key }}"
      register: my_jenkins_plugin_unversioned
      when: >
        'version' not in item.value
      with_dict: "{{ my_jenkins_plugins }}"

    - name: Install plugins with a specific version
      community.general.jenkins_plugin:
        name: "{{ item.key }}"
        version: "{{ item.value['version'] }}"
      register: my_jenkins_plugin_versioned
      when: >
        'version' in item.value
      with_dict: "{{ my_jenkins_plugins }}"

    - name: Initiate the fact
      ansible.builtin.set_fact:
        jenkins_restart_required: false

    - name: Check if restart is required by any of the versioned plugins
      ansible.builtin.set_fact:
        jenkins_restart_required: true
      when: item.changed
      with_items: "{{ my_jenkins_plugin_versioned.results }}"

    - name: Check if restart is required by any of the unversioned plugins
      ansible.builtin.set_fact:
        jenkins_restart_required: true
      when: item.changed
      with_items: "{{ my_jenkins_plugin_unversioned.results }}"

    - name: Restart Jenkins if required
      ansible.builtin.service:
        name: jenkins
        state: restarted
      when: jenkins_restart_required

    - name: Wait for Jenkins to start up
      ansible.builtin.uri:
        url: http://localhost:8080
        status_code: 200
        timeout: 5
      register: jenkins_service_status
      # Keep trying for 5 mins in 5 sec intervals
      retries: 60
      delay: 5
      until: >
        'status' in jenkins_service_status and
        jenkins_service_status['status'] == 200
      when: jenkins_restart_required

    - name: Reset the fact
      ansible.builtin.set_fact:
        jenkins_restart_required: false
      when: jenkins_restart_required

    - name: Plugin pinning
      community.general.jenkins_plugin:
        name: "{{ item.key }}"
        state: "{{ 'pinned' if item.value['pinned'] else 'unpinned'}}"
      when: >
        'pinned' in item.value
      with_dict: "{{ my_jenkins_plugins }}"

    - name: Plugin enabling
      community.general.jenkins_plugin:
        name: "{{ item.key }}"
        state: "{{ 'enabled' if item.value['enabled'] else 'disabled'}}"
      when: >
        'enabled' in item.value
      with_dict: "{{ my_jenkins_plugins }}"

[1mRETURN VALUES:[0m

   plugin  Plugin name.
        returned: success
        sample: build-pipeline-plugin
        type: str

   state   State of the target, after execution.
        returned: success
        sample: present
        type: str

