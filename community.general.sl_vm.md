> MODULE [1mcommunity.general.sl_vm[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/sl_vm.py)

  Creates or cancels SoftLayer instances.
  When created, optionally waits for it to be 'running'.

[1mOPTIONS[0m (red indicates it is required):

   cpus    Count of cpus to be assigned to new virtual instance.
        choices: [1, 2, 4, 8, 16, 32, 56]
        default: null
        type: int

   datacenter  Datacenter for the virtual instance to be deployed.
        choices: [ams01, ams03, che01, dal01, dal05, dal06, dal09, dal10, dal12, dal13, fra02, fra04,
          fra05, hkg02, hou02, lon02, lon04, lon06, mel01, mex01, mil01, mon01, osl01, par01,
          sao01, sea01, seo01, sjc01, sjc03, sjc04, sng01, syd01, syd04, tok02, tor01, wdc01,
          wdc04, wdc06, wdc07]
        default: null
        type: str

   dedicated  Flag to determine if the instance should be deployed in
              dedicated space.
        default: false
        type: bool

   disks   List of disk sizes to be assigned to new virtual instance.
        default: [25]
        elements: int
        type: list

   domain  Domain name to be provided to a virtual instance.
        default: null
        type: str

   flavor  Specify which SoftLayer flavor template to use instead of
           cpus and memory.
        default: null
        type: str

   hostname  Hostname to be provided to a virtual instance.
        default: null
        type: str

   hourly  Flag to determine if the instance should be hourly billed.
        default: true
        type: bool

   image_id  Image Template to be used for new virtual instance.
        default: null
        type: str

   instance_id  Instance ID of the virtual instance to perform action
                option.
        default: null
        type: str

   local_disk  Flag to determine if local disk should be used for the
               new instance.
        default: true
        type: bool

   memory  Amount of memory to be assigned to new virtual instance.
        choices: [1024, 2048, 4096, 6144, 8192, 12288, 16384, 32768, 49152, 65536, 131072, 247808]
        default: null
        type: int

   nic_speed  NIC Speed to be assigned to new virtual instance.
        choices: [10, 100, 1000]
        default: null
        type: int

   os_code  OS Code to be used for new virtual instance.
        default: null
        type: str

   post_uri  URL of a post provisioning script to be loaded and
             executed on virtual instance.
        default: null
        type: str

   private  Flag to determine if the instance should be private only.
        default: false
        type: bool

   private_vlan  VLAN by its ID to be assigned to the private NIC.
        default: null
        type: str

   public_vlan  VLAN by its ID to be assigned to the public NIC.
        default: null
        type: str

   ssh_keys  List of ssh keys by their ID to be assigned to a virtual
             instance.
        default: []
        elements: str
        type: list

   state   Create, or cancel a virtual instance.
           Specify `present' for create, `absent' to cancel.
        choices: [absent, present]
        default: present
        type: str

   tags    Tag or list of tags to be provided to a virtual instance.
        default: null
        type: str

   wait    Flag used to wait for active status before returning.
        default: true
        type: bool

   wait_time  Time in seconds before wait returns.
        default: 600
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

[1mREQUIREMENTS:[0m  softlayer >= 4.1.1


[1mAUTHOR[0m: Matt Colton (@mcltn)

[1mEXAMPLES:[0m
- name: Build instance
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Build instance request
      community.general.sl_vm:
        hostname: instance-1
        domain: anydomain.com
        datacenter: dal09
        tags: ansible-module-test
        hourly: true
        private: false
        dedicated: false
        local_disk: true
        cpus: 1
        memory: 1024
        disks: [25]
        os_code: UBUNTU_LATEST
        wait: false

- name: Build additional instances
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Build instances request
      community.general.sl_vm:
        hostname: "{{ item.hostname }}"
        domain: "{{ item.domain }}"
        datacenter: "{{ item.datacenter }}"
        tags: "{{ item.tags }}"
        hourly: "{{ item.hourly }}"
        private: "{{ item.private }}"
        dedicated: "{{ item.dedicated }}"
        local_disk: "{{ item.local_disk }}"
        cpus: "{{ item.cpus }}"
        memory: "{{ item.memory }}"
        disks: "{{ item.disks }}"
        os_code: "{{ item.os_code }}"
        ssh_keys: "{{ item.ssh_keys }}"
        wait: "{{ item.wait }}"
      with_items:
        - hostname: instance-2
          domain: anydomain.com
          datacenter: dal09
          tags:
            - ansible-module-test
            - ansible-module-test-replicas
          hourly: true
          private: false
          dedicated: false
          local_disk: true
          cpus: 1
          memory: 1024
          disks:
            - 25
            - 100
          os_code: UBUNTU_LATEST
          ssh_keys: []
          wait: true
        - hostname: instance-3
          domain: anydomain.com
          datacenter: dal09
          tags:
            - ansible-module-test
            - ansible-module-test-replicas
          hourly: true
          private: false
          dedicated: false
          local_disk: true
          cpus: 1
          memory: 1024
          disks:
            - 25
            - 100
          os_code: UBUNTU_LATEST
          ssh_keys: []
          wait: true

- name: Cancel instances
  hosts: localhost
  gather_facts: false
  tasks:
    - name: Cancel by tag
      community.general.sl_vm:
        state: absent
        tags: ansible-module-test

