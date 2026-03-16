> MODULE [1mcommunity.general.oneandone_public_ip[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/oneandone_public_ip.py)

  Create, update, and remove public IPs. This module has a dependency
  on 1and1 >= 1.0.

[1mOPTIONS[0m (red indicates it is required):

   api_url  Custom API URL. Overrides the `ONEANDONE_API_URL'
            environment variable.
        default: null
        type: str

   auth_token  Authenticating API token provided by 1&1.
        default: null
        type: str

   datacenter  ID of the datacenter where the IP will be created (only
               for unassigned IPs).
        choices: [US, ES, DE, GB]
        default: US
        type: str

   public_ip_id  The ID of the public IP used with update and delete
                 states.
        default: null
        type: str

   reverse_dns  Reverse DNS name. maxLength=256.
        default: null
        type: str

   state   Define a public IP state to create, remove, or update.
        choices: [present, absent, update]
        default: present
        type: str

   type    Type of IP. Currently, only IPV4 is available.
        choices: [IPV4, IPV6]
        default: IPV4
        type: str

   wait    Wait for the instance to be in state 'running' before
           returning.
        default: true
        type: bool

   wait_interval  Defines the number of seconds to wait when using the
                  _wait_for methods.
        default: 5
        type: int

   wait_timeout  How long before wait gives up, in seconds.
        default: 600
        type: int

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        support: none

[1mREQUIREMENTS:[0m  1and1


[1mAUTHOR[0m: Amel Ajdinovic (@aajdinov), Ethan Devenport (@edevenport)

[1mEXAMPLES:[0m
- name: Create a public IP
  community.general.oneandone_public_ip:
    auth_token: oneandone_private_api_key
    reverse_dns: example.com
    datacenter: US
    type: IPV4

- name: Update a public IP
  community.general.oneandone_public_ip:
    auth_token: oneandone_private_api_key
    public_ip_id: public ip id
    reverse_dns: secondexample.com
    state: update

- name: Delete a public IP
  community.general.oneandone_public_ip:
    auth_token: oneandone_private_api_key
    public_ip_id: public ip id
    state: absent

[1mRETURN VALUES:[0m

   public_ip  Information about the public IP that was processed.
        returned: always
        sample: '{"id": "F77CC589EBC120905B4F4719217BFF6D", "ip": "10.5.132.106"}'
        type: dict

