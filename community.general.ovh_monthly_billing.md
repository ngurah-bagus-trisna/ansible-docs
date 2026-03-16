> MODULE [1mcommunity.general.ovh_monthly_billing[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/ovh_monthly_billing.py)

  Enable monthly billing on OVH cloud instances (be aware OVH does not
  allow to disable it).

[1mOPTIONS[0m (red indicates it is required):

   application_key  The applicationKey to use.
        default: null
        type: str

   application_secret  The application secret to use.
        default: null
        type: str

   consumer_key  The consumer key to use.
        default: null
        type: str

   endpoint  The endpoint to use (for instance `ovh-eu').
        default: null
        type: str

   [1minstance_id[0m  ID of the instance, get it with
                https://api.ovh.com/console/#/cloud/project/%7BserviceName%7D/instance#GET.
        type: str

   [1mproject_id[0m  ID of the project, get it with
               https://api.ovh.com/console/#/cloud/project#GET.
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

[1mREQUIREMENTS:[0m  ovh


[1mAUTHOR[0m: Francois Lallart (@fraff)

[1mEXAMPLES:[0m
- name: Basic usage, using auth from /etc/ovh.conf
  community.general.ovh_monthly_billing:
    project_id: 0c727a20aa144485b70c44dee9123b46
    instance_id: 8fa89ad2-8f08-4220-9fa4-9695ea23e948

# Get openstack cloud ID and instance ID, OVH use them in its API
- name: Get openstack cloud ID and instance ID
  os_server_info:
    cloud: myProjectName
    region_name: myRegionName
    server: myServerName
  register: openstack_servers

- name: Use IDs
  community.general.ovh_monthly_billing:
    project_id: "{{ openstack_servers.0.tenant_id }}"
    instance_id: "{{ openstack_servers.0.id }}"
    application_key: yourkey
    application_secret: yoursecret
    consumer_key: yourconsumerkey

