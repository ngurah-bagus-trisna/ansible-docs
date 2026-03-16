> MODULE [1mcommunity.general.ovh_ip_failover[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ovh_ip_failover.py)

  Manage OVH (French European hosting provider) IP Failover Address.
  For now, this module can only be used to move an IP failover (or
  failover block) between services.

[1mOPTIONS[0m (red indicates it is required):

   [1mapplication_key[0m  The applicationKey to use.
        type: str

   [1mapplication_secret[0m  The application secret to use.
        type: str

   [1mconsumer_key[0m  The consumer key to use.
        type: str

   [1mendpoint[0m  The endpoint to use (for instance `ovh-eu').
        type: str

   [1mname[0m    The IP address to manage (can be a single IP like `1.1.1.1'
           or a block like `1.1.1.1/28').
        type: str

   [1mservice[0m  The name of the OVH service this IP address should be
            routed.
        type: str

   timeout  The timeout in seconds used to wait for a task to be
            completed. Default is 120 seconds.
        default: 120
        type: int

   wait_completion  If true, the module will wait for the IP address
                    to be moved. If false, exit without waiting. The
                    taskId will be returned in module output.
        default: true
        type: bool

   wait_task_completion  If not 0, the module will wait for this task
                         ID to be completed. Use
                         `wait_task_completion' if you want to wait
                         for completion of a previously executed task
                         with `wait_completion=false'. You can execute
                         this module repeatedly on a list of failover
                         IPs using `wait_completion=false' (see
                         examples).
        default: 0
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

[1mNOTES:[0m
      * Uses the Python OVH API
        https://github.com/ovh/python-ovh. You have to create an
        application (a key and secret) with a consumer key as
        described into
        https://docs.ovh.com/gb/en/customer/first-steps-with-ovh-api/.

[1mREQUIREMENTS:[0m  ovh >=  0.4.8


[1mAUTHOR[0m: Pascal HERAUD (@pascalheraud)

[1mEXAMPLES:[0m
# Route an IP address 1.1.1.1 to the service ns666.ovh.net
- community.general.ovh_ip_failover:
    name: 1.1.1.1
    service: ns666.ovh.net
    endpoint: ovh-eu
    application_key: yourkey
    application_secret: yoursecret
    consumer_key: yourconsumerkey
- community.general.ovh_ip_failover:
    name: 1.1.1.1
    service: ns666.ovh.net
    endpoint: ovh-eu
    wait_completion: false
    application_key: yourkey
    application_secret: yoursecret
    consumer_key: yourconsumerkey
  register: moved
- community.general.ovh_ip_failover:
    name: 1.1.1.1
    service: ns666.ovh.net
    endpoint: ovh-eu
    wait_task_completion: "{{moved.taskId}}"
    application_key: yourkey
    application_secret: yoursecret
    consumer_key: yourconsumerkey

