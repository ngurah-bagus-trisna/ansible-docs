> MODULE [1mcommunity.general.hwc_evs_disk[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_evs_disk.py)

  Block storage management.

[1mOPTIONS[0m (red indicates it is required):

   [1mavailability_zone[0m  Specifies the AZ where you want to create the
                      disk.
        type: str

   backup_id  Specifies the ID of the backup that can be used to
              create a disk. This parameter is mandatory when you use
              a backup to create the disk.
        default: null
        type: str

   description  Specifies the disk description. The value can contain
                a maximum of 255 bytes.
        default: null
        type: str

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   enable_full_clone  If the disk is created from a snapshot and
                      linked cloning needs to be used, set this
                      parameter to True.
        default: null
        type: bool

   enable_scsi  If this parameter is set to True, the disk device type
                will be SCSI, which allows ECS OSs to directly access
                underlying storage media. SCSI reservation command is
                supported. If this parameter is set to False, the disk
                device type will be VBD, which supports only simple
                SCSI read/write commands.
                If parameter enable_share is set to True and this
                parameter is not specified, shared SCSI disks are
                created. SCSI EVS disks cannot be created from
                backups, which means that this parameter cannot be
                True if backup_id has been specified.
        default: null
        type: bool

   enable_share  Specifies whether the disk is shareable. The default
                 value is False.
        default: null
        type: bool

   encryption_id  Specifies the encryption ID. The length of it fixes
                  at 36 bytes.
        default: null
        type: str

   enterprise_project_id  Specifies the enterprise project ID. This ID
                          is associated with the disk during the disk
                          creation. If it is not specified, the disk
                          is bound to the default enterprise project.
        default: null
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   image_id  Specifies the image ID. If this parameter is specified,
             the disk is created from an image. BMS system disks
             cannot be created from BMS images.
        default: null
        type: str

   [1mname[0m    Specifies the disk name. The value can contain a maximum of
           255 bytes.
        type: str

   [1mpassword[0m  The password to login with.
        type: str

   [1mproject[0m  The name of the Tenant (Identity v2) or Project (Identity
            v3).
            Currently only project names are supported, and not
            project IDs.
        type: str

   region  The region to which the project belongs.
        default: null
        type: str

   size    Specifies the disk size, in GB. Its values are as follows,
           System disk 1 GB to 1024 GB, Data disk 10 GB to 32768 GB.
           This parameter is mandatory when you create an empty disk
           or use an image or a snapshot to create a disk. If you use
           an image or a snapshot to create a disk, the disk size must
           be greater than or equal to the image or snapshot size.
           This parameter is optional when you use a backup to create
           a disk. If this parameter is not specified, the disk size
           is equal to the backup size.
        default: null
        type: int

   snapshot_id  Specifies the snapshot ID. If this parameter is
                specified, the disk is created from a snapshot.
        default: null
        type: str

   state   Whether the given object should exist in Huawei Cloud.
        choices: [present, absent]
        default: present
        type: str

   timeouts  The timeouts for each operations.
        default: {}
        type: dict
        suboptions:

           create  The timeouts for create operation.
          default: 30m
          type: str

           delete  The timeouts for delete operation.
          default: 30m
          type: str

           update  The timeouts for update operation.
          default: 30m
          type: str

   [1muser[0m    The user name to login with.
           Currently only user names are supported, and not user IDs.
        type: str

   [1mvolume_type[0m  Specifies the disk type. Currently, the value can be
                SSD, SAS, or SATA.
                SSD specifies the ultra-high I/O disk type.
                SAS specifies the high I/O disk type.
                SATA specifies the common I/O disk type.
                If the specified disk type is not available in the AZ,
                the disk will fail to create. If the EVS disk is
                created from a snapshot, the volume_type field must be
                the same as that of the snapshot's source disk.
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
      * For authentication, you can set identity_endpoint using
        the `ANSIBLE_HWC_IDENTITY_ENDPOINT' environment
        variable.
      * For authentication, you can set user using the
        `ANSIBLE_HWC_USER' environment variable.
      * For authentication, you can set password using the
        `ANSIBLE_HWC_PASSWORD' environment variable.
      * For authentication, you can set domain using the
        `ANSIBLE_HWC_DOMAIN' environment variable.
      * For authentication, you can set project using the
        `ANSIBLE_HWC_PROJECT' environment variable.
      * For authentication, you can set region using the
        `ANSIBLE_HWC_REGION' environment variable.
      * Environment variables values will only be used if the
        playbook values are not set.

[1mREQUIREMENTS:[0m  keystoneauth1 >= 3.6.0


[1mAUTHOR[0m: Huawei Inc. (@huaweicloud)

[1mEXAMPLES:[0m
# test create disk
- name: Create a disk
  community.general.hwc_evs_disk:
    availability_zone: "cn-north-1a"
    name: "ansible_evs_disk_test"
    volume_type: "SATA"
    size: 10

[1mRETURN VALUES:[0m

   attachments  Specifies the disk attachment information.
        returned: success
        type: complex
        contains:

           attached_at  Specifies the time when the disk was attached.
                        Time format is 'UTC YYYY-MM-DDTHH:MM:SS'.
          returned: success
          type: str

           attachment_id  Specifies the ID of the attachment
                          information.
          returned: success
          type: str

           device  Specifies the device name.
          returned: success
          type: str

           server_id  Specifies the ID of the server to which the disk
                      is attached.
          returned: success
          type: str

   availability_zone  Specifies the AZ where you want to create the
                      disk.
        returned: success
        type: str

   backup_id  Specifies the ID of the backup that can be used to
              create a disk. This parameter is mandatory when you use
              a backup to create the disk.
        returned: success
        type: str

   backup_policy_id  Specifies the backup policy ID.
        returned: success
        type: str

   created_at  Specifies the time when the disk was created. Time
               format is 'UTC YYYY-MM-DDTHH:MM:SS'.
        returned: success
        type: str

   description  Specifies the disk description. The value can contain
                a maximum of 255 bytes.
        returned: success
        type: str

   enable_full_clone  If the disk is created from a snapshot and
                      linked cloning needs to be used, set this
                      parameter to True.
        returned: success
        type: bool

   enable_scsi  If this parameter is set to True, the disk device type
                will be SCSI, which allows ECS OSs to directly access
                underlying storage media. SCSI reservation command is
                supported. If this parameter is set to False, the disk
                device type will be VBD, which supports only simple
                SCSI read/write commands.
                If parameter enable_share is set to True and this
                parameter is not specified, shared SCSI disks are
                created. SCSI EVS disks cannot be created from
                backups, which means that this parameter cannot be
                True if backup_id has been specified.
        returned: success
        type: bool

   enable_share  Specifies whether the disk is shareable. The default
                 value is False.
        returned: success
        type: bool

   encryption_id  Specifies the encryption ID. The length of it fixes
                  at 36 bytes.
        returned: success
        type: str

   enterprise_project_id  Specifies the enterprise project ID. This ID
                          is associated with the disk during the disk
                          creation. If it is not specified, the disk
                          is bound to the default enterprise project.
        returned: success
        type: str

   image_id  Specifies the image ID. If this parameter is specified,
             the disk is created from an image. BMS system disks
             cannot be created from BMS images.
        returned: success
        type: str

   is_bootable  Specifies whether the disk is bootable.
        returned: success
        type: bool

   is_readonly  Specifies whether the disk is read-only or read/write.
                True indicates that the disk is read-only. False
                indicates that the disk is read/write.
        returned: success
        type: bool

   name    Specifies the disk name. The value can contain a maximum of
           255 bytes.
        returned: success
        type: str

   size    Specifies the disk size, in GB. Its values are as follows,
           System disk 1 GB to 1024 GB, Data disk 10 GB to 32768 GB.
           This parameter is mandatory when you create an empty disk
           or use an image or a snapshot to create a disk. If you use
           an image or a snapshot to create a disk, the disk size must
           be greater than or equal to the image or snapshot size.
           This parameter is optional when you use a backup to create
           a disk. If this parameter is not specified, the disk size
           is equal to the backup size.
        returned: success
        type: int

   snapshot_id  Specifies the snapshot ID. If this parameter is
                specified, the disk is created from a snapshot.
        returned: success
        type: str

   source_volume_id  Specifies the source disk ID. This parameter has
                     a value if the disk is created from a source
                     disk.
        returned: success
        type: str

   status  Specifies the disk status.
        returned: success
        type: str

   tags    Specifies the disk tags.
        returned: success
        type: dict

   volume_type  Specifies the disk type. Currently, the value can be
                SSD, SAS, or SATA.
                SSD specifies the ultra-high I/O disk type.
                SAS specifies the high I/O disk type.
                SATA specifies the common I/O disk type.
                If the specified disk type is not available in the AZ,
                the disk will fail to create. If the EVS disk is
                created from a snapshot, the volume_type field must be
                the same as that of the snapshot's source disk.
        returned: success
        type: str

