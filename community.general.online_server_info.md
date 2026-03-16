> MODULE [1mcommunity.general.online_server_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/online_server_info.py)

  Gather information about the servers.
  https://www.online.net/en/dedicated-server.

[1mOPTIONS[0m (red indicates it is required):

   api_timeout  HTTP timeout to Online API in seconds.
        aliases: [timeout]
        default: 30
        type: int

   [1mapi_token[0m  Online OAuth token.
        aliases: [oauth_token]
        type: str

   api_url  Online API URL.
        aliases: [base_url]
        default: https://api.online.net
        type: str

   validate_certs  Validate SSL certs of the Online API.
        default: true
        type: bool

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * Also see the API documentation on
        https://console.online.net/en/api/.
      * If `api_token' is not set within the module, the
        following environment variables can be used in
        decreasing order of precedence `ONLINE_TOKEN',
        `ONLINE_API_KEY', `ONLINE_OAUTH_TOKEN',
        `ONLINE_API_TOKEN'.
      * If one wants to use a different `api_url' one can also
        set the `ONLINE_API_URL' environment variable.

[1mAUTHOR[0m: Remy Leone (@remyleone)

[1mEXAMPLES:[0m
- name: Gather Online server information
  community.general.online_server_info:
    api_token: '0d1627e8-bbf0-44c5-a46f-5c4d3aef033f'
  register: result

- ansible.builtin.debug:
    msg: "{{ result.online_server_info }}"

[1mRETURN VALUES:[0m

   online_server_info  Response from Online API.
                       For more details please refer to:
                       https://console.online.net/en/api/.
        elements: dict
        returned: success
        sample:
          online_server_info:
          - abuse: abuse@example.com
            anti_ddos: false
            bmc:
              session_key: null
            boot_mode: normal
            contacts:
              owner: foobar
              tech: foobar
            disks:
            - $ref: /api/v1/server/hardware/disk/68452
            - $ref: /api/v1/server/hardware/disk/68453
            drive_arrays:
            - disks:
              - $ref: /api/v1/server/hardware/disk/68452
              - $ref: /api/v1/server/hardware/disk/68453
              raid_controller:
                $ref: /api/v1/server/hardware/raidController/9910
              raid_level: RAID1
            hardware_watch: true
            hostname: sd-42
            id: 42
            ip:
            - address: 195.154.172.149
              mac: 28:92:4a:33:5e:c6
              reverse: 195-154-172-149.rev.poneytelecom.eu.
              switch_port_state: up
              type: public
            - address: 10.90.53.212
              mac: 28:92:4a:33:5e:c7
              reverse: null
              switch_port_state: up
              type: private
            last_reboot: '2018-08-23T08:32:03.000Z'
            location:
              block: A
              datacenter: DC3
              position: 19
              rack: A23
              room: 4 4-4
            network:
              ip:
              - 195.154.172.149
              ipfo: []
              private:
              - 10.90.53.212
            offer: Pro-1-S-SATA
            os:
              name: FreeBSD
              version: 11.1-RELEASE
            power: 'ON'
            proactive_monitoring: false
            raid_controllers:
            - $ref: /api/v1/server/hardware/raidController/9910
            support: Basic service level
        type: list

