> MODULE [1mcommunity.general.statusio_maintenance[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/statusio_maintenance.py)

  Creates or deletes a maintenance window for status.io.

[1mOPTIONS[0m (red indicates it is required):

   all_infrastructure_affected  If it affects all components and
                                containers.
        default: false
        type: bool

   [1mapi_id[0m  Your unique API ID from status.io.
        type: str

   [1mapi_key[0m  Your unique API Key from status.io.
        type: str

   automation  Automatically start and end the maintenance window.
        default: false
        type: bool

   components  The given name of your component (server name).
        aliases: [component]
        default: null
        elements: str
        type: list

   containers  The given name of your container (data center).
        aliases: [container]
        default: null
        elements: str
        type: list

   desc    Message describing the maintenance window.
        default: Created by Ansible
        type: str

   maintenance_id  The maintenance ID number when deleting a
                   maintenance window.
        default: null
        type: str

   maintenance_notify_1_hr  Notify subscribers 1 hour before
                            maintenance start time.
        default: false
        type: bool

   maintenance_notify_24_hr  Notify subscribers 24 hours before
                             maintenance start time.
        default: false
        type: bool

   maintenance_notify_72_hr  Notify subscribers 72 hours before
                             maintenance start time.
        default: false
        type: bool

   maintenance_notify_now  Notify subscribers now.
        default: false
        type: bool

   minutes  The length of time in UTC that the maintenance will run
            (starting from playbook runtime).
        default: 10
        type: int

   start_date  Date maintenance is expected to start (Month/Day/Year)
               (UTC).
               End Date is worked out from `start_date' + `minutes'.
        default: null
        type: str

   start_time  Time maintenance is expected to start (Hour:Minutes)
               (UTC).
               End Time is worked out from `start_time' + `minutes'.
        default: null
        type: str

   state   Desired state of the package.
        choices: [present, absent]
        default: present
        type: str

   [1mstatuspage[0m  Your unique StatusPage ID from status.io.
        type: str

   title   A descriptive title for the maintenance window.
        default: A new maintenance window
        type: str

   url     Status.io API URL. A private apiary can be used instead.
        default: https://api.status.io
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

[1mNOTES:[0m
      * You can use the apiary API URL
        (http://docs.statusio.apiary.io/) to capture API
        traffic.
      * Use start_date and start_time with minutes to set future
        maintenance window.

[1mAUTHOR[0m: Benjamin Copeland (@bhcopeland) <ben@copeland.me.uk>

[1mEXAMPLES:[0m
- name: Create a maintenance window for 10 minutes on server1, with automation to stop the maintenance
  community.general.statusio_maintenance:
    title: Router Upgrade from ansible
    desc: Performing a Router Upgrade
    components: server1.example.com
    api_id: api_id
    api_key: api_key
    statuspage: statuspage_id
    maintenance_notify_1_hr: true
    automation: true

- name: Create a maintenance window for 60 minutes on server1 and server2
  community.general.statusio_maintenance:
    title: Routine maintenance
    desc: Some security updates
    components:
      - server1.example.com
      - server2.example.com
    minutes: 60
    api_id: api_id
    api_key: api_key
    statuspage: statuspage_id
    maintenance_notify_1_hr: true
    automation: true
  delegate_to: localhost

- name: Create a future maintenance window for 24 hours to all hosts inside the Primary Data Center
  community.general.statusio_maintenance:
    title: Data center downtime
    desc: Performing a Upgrade to our data center
    components: Primary Data Center
    api_id: api_id
    api_key: api_key
    statuspage: statuspage_id
    start_date: 01/01/2016
    start_time: 12:00
    minutes: 1440

- name: Delete a maintenance window
  community.general.statusio_maintenance:
    title: Remove a maintenance window
    maintenance_id: 561f90faf74bc94a4700087b
    statuspage: statuspage_id
    api_id: api_id
    api_key: api_key
    state: absent

