> MODULE [1mcommunity.general.vexata_eg[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vexata_eg.py)

  Create or delete export groups on a Vexata VX100 array.
  An export group is a tuple of a volume group, initiator group and
  port group that allows a set of volumes to be exposed to one or more
  hosts through specific array ports.

[1mOPTIONS[0m (red indicates it is required):

   [1marray[0m   Vexata VX100 array hostname or IPv4 Address.
        type: str

   ig      Initiator group name.
        default: null
        type: str

   [1mname[0m    Export group name.
        type: str

   password  Vexata API user password.
             Uses the `VEXATA_PASSWORD' environment variable as a
             fallback.
        default: null
        type: str

   pg      Port group name.
        default: null
        type: str

   state   Creates export group when present or delete when absent.
        choices: [present, absent]
        default: present
        type: str

   user    Vexata API user with administrative privileges.
           Uses the `VEXATA_USER' environment variable as a fallback.
        default: null
        type: str

   validate_certs  Allows connection when SSL certificates are not
                   valid. Set to `false' when certificates are not
                   trusted.
                   If set to `true', please make sure Python >= 2.7.9
                   is installed on the given machine.
        default: false
        type: bool

   vg      Volume group name.
        default: null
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

[1mREQUIREMENTS:[0m  Vexata VX100 storage array with VXOS >= v3.5.0 on
        storage array, vexatapi >= 0.0.1,
        `VEXATA_USER' and `VEXATA_PASSWORD'
        environment variables must be set if user and
        password arguments are not passed to the
        module directly.


[1mAUTHOR[0m: Sandeep Kasargod (@vexata)

[1mEXAMPLES:[0m
- name: Create export group named db_export.
  community.general.vexata_eg:
    name: db_export
    vg: dbvols
    ig: dbhosts
    pg: pg1
    state: present
    array: vx100_ultra.test.com
    user: admin
    password: secret

- name: Delete export group named db_export
  community.general.vexata_eg:
    name: db_export
    state: absent
    array: vx100_ultra.test.com
    user: admin
    password: secret

