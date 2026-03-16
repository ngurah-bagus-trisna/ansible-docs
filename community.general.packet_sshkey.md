> MODULE [1mcommunity.general.packet_sshkey[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/packet_sshkey.py)

  Create/delete an SSH key in Packet host.
  API is documented at
  https://www.packet.net/help/api/#page:ssh-keys,header:ssh-keys-ssh-keys-post.

[1mOPTIONS[0m (red indicates it is required):

   auth_token  Packet API token. You can also supply it in environment
               variable `PACKET_API_TOKEN'.
        default: null
        type: str

   fingerprint  Fingerprint of the key which you want to remove.
        default: null
        type: str

   id      UUID of the key which you want to remove.
        default: null
        type: str

   key     Public Key string (`{type} {base64 encoded key}
           {description}').
        default: null
        type: str

   key_file  File with the public key.
        default: null
        type: path

   label   Label for the key. If you keep it empty, it will be read
           from key string.
        aliases: [name]
        default: null
        type: str

   state   Indicate desired state of the target.
        choices: [present, absent]
        default: present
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

[1mREQUIREMENTS:[0m  packet-python


[1mAUTHOR[0m: Tomas Karasek (@t0mk) <tom.to.the.k@gmail.com>

[1mEXAMPLES:[0m
# All the examples assume that you have your Packet API token in env var PACKET_API_TOKEN.
# You can also pass the api token in module param auth_token.

- name: Create sshkey from string
  hosts: localhost
  tasks:
    community.general.packet_sshkey:
      key: "{{ lookup('file', 'my_packet_sshkey.pub') }}"

- name: Create sshkey from file
  hosts: localhost
  tasks:
    community.general.packet_sshkey:
      label: key from file
      key_file: ~/ff.pub

- name: Remove sshkey by id
  hosts: localhost
  tasks:
    community.general.packet_sshkey:
      state: absent
      id: eef49903-7a09-4ca1-af67-4087c29ab5b6

[1mRETURN VALUES:[0m

   changed  True if a sshkey was created or removed.
        returned: always
        sample: true
        type: bool

   sshkeys  Information about sshkeys that were created/removed.
        returned: always
        sample: [{fingerprint: '5c:93:74:7c:ed:07:17:62:28:75:79:23:d6:08:93:46', id: 41d61bd8-3342-428b-a09c-e67bdd18a9b7,
            key: ssh-dss AAAAB3NzaC1kc3MAAACBA ... MdDxfmcsCslJKgoRKSmQpCwXQtN2g== user@server,
            label: mynewkey33}]
        type: list

