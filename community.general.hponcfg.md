> MODULE [1mcommunity.general.hponcfg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hponcfg.py)

  This modules configures the HP iLO interface using `hponcfg'.

[1mOPTIONS[0m (red indicates it is required):

   executable  Path to the hponcfg executable (`hponcfg' which uses
               `PATH').
        default: hponcfg
        type: str

   minfw   The minimum firmware level needed.
        default: null
        type: str

   [1mpath[0m    The XML file as accepted by `hponcfg'.
        aliases: [src]
        type: path

   verbose  Run `hponcfg' in verbose mode (-v).
        default: false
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
      * You need a working `hponcfg' on the target system.

[1mREQUIREMENTS:[0m  hponcfg tool


[1mAUTHOR[0m: Dag Wieers (@dagwieers)

[1mEXAMPLES:[0m
- name: Example hponcfg configuration XML
  ansible.builtin.copy:
    content: |
      <ribcl VERSION="2.0">
        <login USER_LOGIN="user" PASSWORD="password">
          <rib_info MODE="WRITE">
            <mod_global_settings>
              <session_timeout value="0"/>
              <ssh_status value="Y"/>
              <ssh_port value="22"/>
              <serial_cli_status value="3"/>
              <serial_cli_speed value="5"/>
            </mod_global_settings>
          </rib_info>
        </login>
      </ribcl>
    dest: /tmp/enable-ssh.xml

- name: Configure HP iLO using enable-ssh.xml
  community.general.hponcfg:
    src: /tmp/enable-ssh.xml

- name: Configure HP iLO on VMware ESXi hypervisor
  community.general.hponcfg:
    src: /tmp/enable-ssh.xml
    executable: /opt/hp/tools/hponcfg

