> MODULE [1mcommunity.general.opendj_backendprop[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/opendj_backendprop.py)

  This module will update settings for OpenDJ with the command
  set-backend-prop.
  It will check first using de get-backend-prop if configuration needs
  to be applied.

[1mOPTIONS[0m (red indicates it is required):

   [1mbackend[0m  The name of the backend on which the property needs to be
            updated.
        type: str

   [1mhostname[0m  The hostname of the OpenDJ server.
        type: str

   [1mname[0m    The configuration setting to update.
        type: str

   opendj_bindir  The path to the bin directory of OpenDJ.
        default: /opt/opendj/bin
        type: path

   password  The password for the `cn=Directory Manager' user.
             Either password or passwordfile is needed.
        default: null
        type: str

   passwordfile  Location to the password file which holds the
                 password for the `cn=Directory Manager' user.
                 Either password or passwordfile is needed.
        default: null
        type: path

   [1mport[0m    The Admin port on which the OpenDJ instance is available.
        type: str

   state   If configuration needs to be added/updated.
        default: present
        type: str

   username  The username to connect to.
        default: cn=Directory Manager
        type: str

   [1mvalue[0m   The value for the configuration item.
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

[1mAUTHOR[0m: Werner Dijkerman (@dj-wasabi)

[1mEXAMPLES:[0m
- name: Add or update OpenDJ backend properties
  opendj_backendprop:
    hostname: localhost
    port: 4444
    username: "cn=Directory Manager"
    password: password
    backend: userRoot
    name: index-entry-limit
    value: 5000

