> MODULE [1mcommunity.general.ovh_ip_loadbalancing_backend[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ovh_ip_loadbalancing_backend.py)

  Manage OVH (French European hosting provider) LoadBalancing IP
  backends.

[1mOPTIONS[0m (red indicates it is required):

   [1mapplication_key[0m  The applicationKey to use.
        type: str

   [1mapplication_secret[0m  The application secret to use.
        type: str

   [1mbackend[0m  The IP address of the backend to update / modify / delete.
        type: str

   [1mconsumer_key[0m  The consumer key to use.
        type: str

   [1mendpoint[0m  The endpoint to use (for instance `ovh-eu').
        type: str

   [1mname[0m    Name of the LoadBalancing internal name (`ip-X.X.X.X').
        type: str

   probe   Determines the type of probe to use for this backend.
        choices: [none, http, icmp, oco]
        default: none
        type: str

   state   Determines whether the backend is to be created/modified or
           deleted.
        choices: [present, absent]
        default: present
        type: str

   timeout  The timeout in seconds used to wait for a task to be
            completed.
        default: 120
        type: int

   weight  Determines the weight for this backend.
        default: 8
        type: int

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
      * Uses the Python OVH API
        https://github.com/ovh/python-ovh. You have to create an
        application (a key and secret) with a consumer key as
        described into
        https://docs.ovh.com/gb/en/customer/first-steps-with-ovh-api/.

[1mREQUIREMENTS:[0m  ovh > 0.3.5


[1mAUTHOR[0m: Pascal Heraud (@pascalheraud)

[1mEXAMPLES:[0m
- name: Adds or modify the backend '212.1.1.1' to a loadbalancing 'ip-1.1.1.1'
  ovh_ip_loadbalancing:
    name: ip-1.1.1.1
    backend: 212.1.1.1
    state: present
    probe: none
    weight: 8
    endpoint: ovh-eu
    application_key: yourkey
    application_secret: yoursecret
    consumer_key: yourconsumerkey

- name: Removes a backend '212.1.1.1' from a loadbalancing 'ip-1.1.1.1'
  ovh_ip_loadbalancing:
    name: ip-1.1.1.1
    backend: 212.1.1.1
    state: absent
    endpoint: ovh-eu
    application_key: yourkey
    application_secret: yoursecret
    consumer_key: yourconsumerkey

