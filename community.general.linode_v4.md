> MODULE [1mcommunity.general.linode_v4[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/linode_v4.py)

  Manage instances on the Linode cloud.

[1mOPTIONS[0m (red indicates it is required):

   [1maccess_token[0m  The Linode API v4 access token. It may also be
                 specified by exposing the `LINODE_ACCESS_TOKEN'
                 environment variable.
                 See
                 https://www.linode.com/docs/api#access-and-authentication.
        type: str

   authorized_keys  A list of SSH public key parts to deploy for the
                    root user.
        default: null
        elements: str
        type: list

   group   The group that the instance should be marked under. Please
           note, that group labelling is deprecated but still
           supported. The encouraged method for marking instances is
           to use tags.
        default: null
        type: str

   image   The image of the instance. This is a required parameter
           only when creating Linode instances.
           See https://www.linode.com/docs/api/images/.
        default: null
        type: str

   [1mlabel[0m   The instance label. This label is used as the main
           determiner for idempotence for the module and is therefore
           mandatory.
        type: str

   private_ip  If `true', the created Linode will have private
               networking enabled and assigned a private IPv4 address.
        default: false
        type: bool

   region  The region of the instance. This is a required parameter
           only when creating Linode instances. See
           https://www.linode.com/docs/api/regions/.
        default: null
        type: str

   root_pass  The password for the root user. If not specified, one
              will be generated. This generated password will be
              available in the task success JSON.
        default: null
        type: str

   stackscript_data  An object containing arguments to any User
                     Defined Fields present in the StackScript used
                     when creating the instance. Only valid when a
                     `stackscript_id' is provided.
                     See
                     https://www.linode.com/docs/api/stackscripts/.
        default: null
        type: dict

   stackscript_id  The numeric ID of the StackScript to use when
                   creating the instance.
                   See https://www.linode.com/docs/api/stackscripts/.
        default: null
        type: int

   [1mstate[0m   The desired instance state.
        choices: [present, absent]
        type: str

   tags    The tags that the instance should be marked under.
           See https://www.linode.com/docs/api/tags/.
        default: null
        elements: str
        type: list

   type    The type of the instance. This is a required parameter only
           when creating Linode instances.
           See https://www.linode.com/docs/api/linode-types/.
        default: null
        type: str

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
      * No Linode resizing is currently implemented. This module
        will, in time, replace the current Linode module which
        uses deprecated API bindings on the Linode side.

[1mREQUIREMENTS:[0m  linode_api4 >= 2.0.0


[1mAUTHOR[0m: Luke Murphy (@decentral1se)

[1mEXAMPLES:[0m
- name: Create a new Linode.
  community.general.linode_v4:
    label: new-linode
    type: g6-nanode-1
    region: eu-west
    image: linode/debian9
    root_pass: passw0rd
    authorized_keys:
      - "ssh-rsa ..."
    stackscript_id: 1337
    stackscript_data:
      variable: value
    state: present

- name: Delete that new Linode.
  community.general.linode_v4:
    label: new-linode
    state: absent

[1mRETURN VALUES:[0m

   instance  The instance description in JSON serialized form.
        returned: Always.
        sample:
          alerts:
            cpu: 90
            io: 10000
            network_in: 10
            network_out: 10
            transfer_quota: 80
          backups:
            enabled: false
            schedule:
              day: null
              window: null
          created: '2018-09-26T08:12:33'
          group: Foobar Group
          hypervisor: kvm
          id: 10480444
          image: linode/centos7
          ipv4:
          - 130.132.285.233
          ipv6: 2a82:7e00::h03c:46ff:fe04:5cd2/64
          label: lin-foo
          region: eu-west
          root_pass: foobar
          specs:
            disk: 25600
            memory: 1024
            transfer: 1000
            vcpus: 1
          status: running
          tags: []
          type: g6-nanode-1
          updated: '2018-09-26T10:10:14'
          watchdog_enabled: true
        type: dict

