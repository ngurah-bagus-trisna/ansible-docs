> MODULE [1mcommunity.general.hwc_smn_topic[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/hwc_smn_topic.py)

  Represents a SMN notification topic resource.

[1mOPTIONS[0m (red indicates it is required):

   display_name  Topic display name, which is presented as the name of
                 the email sender in an email message. The topic
                 display name contains a maximum of 192 bytes.
        default: null
        type: str

   [1mdomain[0m  The name of the Domain to scope to (Identity v3).
           Currently only domain names are supported, and not domain
           IDs.
        type: str

   id      The ID of resource to be managed.
        default: null
        type: str

   [1midentity_endpoint[0m  The Identity authentication URL.
        type: str

   [1mname[0m    Name of the topic to be created. The topic name is a string
           of 1 to 256 characters. It must contain upper- or
           lower-case letters, digits, hyphens (`-'), and underscores
           (`_'), and must start with a letter or digit.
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

   state   Whether the given object should exist in Huawei Cloud.
        choices: [present, absent]
        default: present
        type: str

   [1muser[0m    The user name to login with.
           Currently only user names are supported, and not user IDs.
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

[1mREQUIREMENTS:[0m  requests >= 2.18.4, keystoneauth1 >= 3.6.0


[1mAUTHOR[0m: Huawei Inc. (@huaweicloud)

[1mEXAMPLES:[0m
- name: Create a smn topic
  community.general.hwc_smn_topic:
    identity_endpoint: "{{ identity_endpoint }}"
    user_name: "{{ user_name }}"
    password: "{{ password }}"
    domain_name: "{{ domain_name }}"
    project_name: "{{ project_name }}"
    region: "{{ region }}"
    name: "ansible_smn_topic_test"
    state: present

[1mRETURN VALUES:[0m

   create_time  Time when the topic was created.
        returned: success
        type: str

   display_name  Topic display name, which is presented as the name of
                 the email sender in an email message. The topic
                 display name contains a maximum of 192 bytes.
        returned: success
        type: str

   name    Name of the topic to be created. The topic name is a string
           of 1 to 256 characters. It must contain upper- or
           lower-case letters, digits, hyphens (`-'), and underscores
           (`_'), and must start with a letter or digit.
        returned: success
        type: str

   push_policy  Message pushing policy. `0' indicates that the message
                sending fails and the message is cached in the queue.
                `1' indicates that the failed message is discarded.
        returned: success
        type: int

   topic_urn  Resource identifier of a topic, which is unique.
        returned: success
        type: str

   update_time  Time when the topic was updated.
        returned: success
        type: str

