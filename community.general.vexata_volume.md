> MODULE [1mcommunity.general.vexata_volume[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/vexata_volume.py)

  Create, deletes or extend volumes on a Vexata VX100 array.

[1mOPTIONS[0m (red indicates it is required):

   [1marray[0m   Vexata VX100 array hostname or IPv4 Address.
        type: str

   [1mname[0m    Volume name.
        type: str

   password  Vexata API user password.
             Uses the `VEXATA_PASSWORD' environment variable as a
             fallback.
        default: null
        type: str

   size    Volume size in M, G, T units. M=2^20, G=2^30, T=2^40 bytes.
        default: null
        type: str

   state   Creates/Modifies volume when present or removes when
           absent.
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
- name: Create new 2 TiB volume named foo
  community.general.vexata_volume:
    name: foo
    size: 2T
    state: present
    array: vx100_ultra.test.com
    user: admin
    password: secret

- name: Expand volume named foo to 4 TiB
  community.general.vexata_volume:
    name: foo
    size: 4T
    state: present
    array: vx100_ultra.test.com
    user: admin
    password: secret

- name: Delete volume named foo
  community.general.vexata_volume:
    name: foo
    state: absent
    array: vx100_ultra.test.com
    user: admin
    password: secret

