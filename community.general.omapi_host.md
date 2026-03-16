> MODULE [1mcommunity.general.omapi_host[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/omapi_host.py)

  Manage OMAPI hosts into compatible DHCPd servers.

[1mOPTIONS[0m (red indicates it is required):

   ddns    Enable dynamic DNS updates for this host.
        default: false
        type: bool

   host    Sets OMAPI server host to interact with.
        default: localhost
        type: str

   hostname  Sets the host lease hostname (mandatory if
             `state=present').
        aliases: [name]
        default: null
        type: str

   ip      Sets the lease host IP address.
        default: null
        type: str

   [1mkey[0m     Sets the TSIG key content for authenticating against OMAPI
           server.
        type: str

   [1mkey_name[0m  Sets the TSIG key name for authenticating against OMAPI
             server.
        type: str

   [1mmacaddr[0m  Sets the lease host MAC address.
        type: str

   port    Sets the OMAPI server port to interact with.
        default: 7911
        type: int

   [1mstate[0m   Create or remove OMAPI host.
        choices: [absent, present]
        type: str

   statements  Attach a list of OMAPI DHCP statements with host lease
               (without ending semicolon).
        default: []
        elements: str
        type: list

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: none

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  pypureomapi


[1mAUTHOR[0m: Loic Blot (@nerzhul)

[1mEXAMPLES:[0m
- name: Add a host using OMAPI
  community.general.omapi_host:
    key_name: defomapi
    key: +bFQtBCta6j2vWkjPkNFtgA==
    host: 10.98.4.55
    macaddr: 44:dd:ab:dd:11:44
    name: server01
    ip: 192.168.88.99
    ddns: true
    statements:
      - filename "pxelinux.0"
      - next-server 1.1.1.1
    state: present

- name: Remove a host using OMAPI
  community.general.omapi_host:
    key_name: defomapi
    key: +bFQtBCta6j2vWkjPkNFtgA==
    host: 10.1.1.1
    macaddr: 00:66:ab:dd:11:44
    state: absent

[1mRETURN VALUES:[0m

   lease   Dictionary containing host information.
        returned: success
        type: complex
        contains:

           hardware-address  MAC address.
          returned: success
          sample: 00:11:22:33:44:55
          type: str

           hardware-type  Hardware type, generally `1'.
          returned: success
          sample: 1
          type: int

           ip-address  IP address, if there is.
          returned: success
          sample: 192.168.1.5
          type: str

           name  Hostname.
          returned: success
          sample: mydesktop
          type: str

