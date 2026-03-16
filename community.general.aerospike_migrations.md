> MODULE [1mcommunity.general.aerospike_migrations[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/aerospike_migrations.py)

  This can be used to check for migrations in a cluster. This makes it
  easy to do a rolling upgrade/update on Aerospike nodes.
  If waiting for migrations is not desired, simply just poll until
  port 3000 if available or `asinfo -v status' returns ok.

[1mOPTIONS[0m (red indicates it is required):

   connect_timeout  How long to try to connect before giving up
                    (milliseconds).
        default: 1000
        type: int

   consecutive_good_checks  How many times should the cluster report
                            "no migrations" consecutively before
                            returning OK back to ansible?
        default: 3
        type: int

   fail_on_cluster_change  Fail if the cluster key changes if
                           something else is changing the cluster, we
                           may want to fail.
        default: true
        type: bool

   host    Which host do we use as seed for info connection.
        default: localhost
        type: str

   [1mlocal_only[0m  Do you wish to only check for migrations on the local
               node before returning, or do you want all nodes in the
               cluster to finish before returning?
        type: bool

   migrate_rx_key  The metric key used to determine if we have rx
                   migrations remaining. Changeable due to backwards
                   compatibility.
        default: migrate_rx_partitions_remaining
        type: str

   migrate_tx_key  The metric key used to determine if we have tx
                   migrations remaining. Changeable due to backwards
                   compatibility.
        default: migrate_tx_partitions_remaining
        type: str

   min_cluster_size  Check will return bad until cluster size is met
                     or until tries is exhausted.
        default: 1
        type: int

   port    Which port to connect to Aerospike on (service port).
        default: 3000
        type: int

   sleep_between_checks  How long to sleep between each check
                         (seconds).
        default: 60
        type: int

   target_cluster_size  When all aerospike builds in the cluster are
                        greater than version 4.3, then the
                        `cluster-stable' info command will be used.
                        Inside this command, you can optionally
                        specify what the target cluster size is - but
                        it is not necessary. You can still rely on
                        `min_cluster_size' if you do not want to use
                        this option.
                        If this option is specified on a cluster that
                        has at least one host <4.3 then it will be
                        ignored until the min version reaches 4.3.
        default: null
        type: int

   tries_limit  How many times do we poll before giving up and
                failing?
        default: 300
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

[1mAUTHOR[0m: Albert Autin (@Alb0t)

[1mEXAMPLES:[0m
# check for migrations on local node
- name: Wait for migrations on local node before proceeding
  community.general.aerospike_migrations:
    host: "localhost"
    connect_timeout: 2000
    consecutive_good_checks: 5
    sleep_between_checks: 15
    tries_limit: 600
    local_only: false

# example playbook:
- name: Upgrade aerospike
  hosts: all
  become: true
  serial: 1
  tasks:
    - name: Install dependencies
      ansible.builtin.apt:
        name:
          - python
          - python-pip
          - python-setuptools
        state: latest
    - name: Setup aerospike
      ansible.builtin.pip:
        name: aerospike
# check for migrations every (sleep_between_checks)
# If at least (consecutive_good_checks) checks come back OK in a row, then return OK.
# Will exit if any exception, which can be caused by bad nodes,
# nodes not returning data, or other reasons.
# Maximum runtime before giving up in this case will be:
# Tries Limit * Sleep Between Checks * delay * retries
    - name: Wait for aerospike migrations
      community.general.aerospike_migrations:
        local_only: true
        sleep_between_checks: 1
        tries_limit: 5
        consecutive_good_checks: 3
        fail_on_cluster_change: true
        min_cluster_size: 3
        target_cluster_size: 4
      register: migrations_check
      until: migrations_check is succeeded
      changed_when: false
      delay: 60
      retries: 120
    - name: Another thing
      ansible.builtin.shell: |
        echo foo
    - name: Reboot
      ansible.builtin.reboot:

