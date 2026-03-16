> MODULE [1mcommunity.general.jenkins_script[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/jenkins_script.py)

  The `jenkins_script' module takes a script plus a dict of values to
  use within the script and returns the result of the script being
  run.

[1mOPTIONS[0m (red indicates it is required):

   args    A dict of key-value pairs used in formatting the script
           using string.Template (see
           https://docs.python.org/2/library/string.html#template-strings).
        default: null
        type: dict

   password  The password to connect to the jenkins server with.
        default: null
        type: str

   [1mscript[0m  The groovy script to be executed. This gets passed as a
           string Template if args is defined.
        type: str

   timeout  The request timeout in seconds.
        default: 10
        type: int

   url     The jenkins server to execute the script against. The
           default is a local jenkins instance that is not being
           proxied through a webserver.
        default: http://localhost:8080
        type: str

   user    The username to connect to the jenkins server with.
        default: null
        type: str

   validate_certs  If set to `false', the SSL certificates will not be
                   validated. This should only set to `false' used on
                   personally controlled sites using self-signed
                   certificates as it avoids verifying the source
                   site.
        default: true
        type: bool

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
      * Since the script can do anything this does not report on
        changes. Knowing the script is being run it is important
        to set `changed_when' for the ansible output to be clear
        on any alterations made.

[1mAUTHOR[0m: James Hogarth (@hogarthj)

[1mEXAMPLES:[0m
- name: Obtaining a list of plugins
  community.general.jenkins_script:
    script: 'println(Jenkins.instance.pluginManager.plugins)'
    user: admin
    password: admin

- name: Setting master using a variable to hold a more complicate script
  ansible.builtin.set_fact:
    setmaster_mode: |
      import jenkins.model.*
      instance = Jenkins.getInstance()
      instance.setMode(${jenkins_mode})
      instance.save()

- name: Use the variable as the script
  community.general.jenkins_script:
    script: "{{ setmaster_mode }}"
    args:
      jenkins_mode: Node.Mode.EXCLUSIVE

- name: Interacting with an untrusted HTTPS connection
  community.general.jenkins_script:
    script: "println(Jenkins.instance.pluginManager.plugins)"
    user: admin
    password: admin
    url: https://localhost
    validate_certs: false # only do this when you trust the network!

[1mRETURN VALUES:[0m

   output  Result of script.
        returned: success
        sample: 'Result: true'
        type: str

