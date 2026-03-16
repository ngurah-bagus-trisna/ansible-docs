> MODULE [1mcommunity.general.open_iscsi[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/open_iscsi.py)

  Discover targets on given portal, (dis)connect targets, mark targets
  to manually or auto start, return device nodes of connected targets.

[1mOPTIONS[0m (red indicates it is required):

   auto_node_startup  Whether the target node should be automatically
                      connected at startup.
        aliases: [automatic]
        default: null
        type: bool

   auto_portal_startup  Whether the target node portal should be
                        automatically connected at startup.
        default: null
        type: bool

   discover  Whether the list of target nodes on the portal should be
             (re)discovered and added to the persistent iSCSI
             database.
             Keep in mind that `iscsiadm' discovery resets
             configuration, like `node.startup' to manual, hence
             combined with `auto_node_startup=true' will always return
             a changed state.
        default: false
        type: bool

   login   Whether the target node should be connected.
           When `target' is omitted, will login to all available.
        aliases: [state]
        default: null
        type: bool

   node_auth  The value for `node.session.auth.authmethod'.
        default: CHAP
        type: str

   node_pass  The value for `node.session.auth.password'.
        default: null
        type: str

   node_pass_in  The value for `node.session.auth.password_in'.
        default: null
        type: str

   node_user  The value for `node.session.auth.username'.
        default: null
        type: str

   node_user_in  The value for `node.session.auth.username_in'.
        default: null
        type: str

   port    The port on which the iSCSI target process listens.
        default: '3260'
        type: str

   portal  The domain name or IP address of the iSCSI target.
        aliases: [ip]
        default: null
        type: str

   rescan  Rescan an established session for discovering new targets.
           When `target' is omitted, will rescan all sessions.
        default: false
        type: bool

   show_nodes  Whether the list of nodes in the persistent iSCSI
               database should be returned by the module.
        default: false
        type: bool

   target  The iSCSI target name.
        aliases: [name, targetname]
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

[1mREQUIREMENTS:[0m  open_iscsi library and tools (iscsiadm)


[1mAUTHOR[0m: Serge van Ginderachter (@srvg)

[1mEXAMPLES:[0m
- name: Perform a discovery on sun.com and show available target nodes
  community.general.open_iscsi:
    show_nodes: true
    discover: true
    portal: sun.com

- name: Perform a discovery on 10.1.2.3 and show available target nodes
  community.general.open_iscsi:
    show_nodes: true
    discover: true
    ip: 10.1.2.3

- name: Discover targets on portal and login to the ones available
  community.general.open_iscsi:
    portal: '{{ iscsi_target }}'
    login: true
    discover: true

- name: Connect to the named target, after updating the local persistent database (cache)
  community.general.open_iscsi:
    login: true
    target: iqn.1986-03.com.sun:02:f8c1f9e0-c3ec-ec84-c9c9-8bfb0cd5de3d

- name: Disconnect from the cached named target
  community.general.open_iscsi:
    login: false
    target: iqn.1986-03.com.sun:02:f8c1f9e0-c3ec-ec84-c9c9-8bfb0cd5de3d

- name: Override and disable automatic portal login on specific portal
  community.general.open_iscsi:
    login: false
    portal: 10.1.1.250
    auto_portal_startup: false
    target: iqn.1986-03.com.sun:02:f8c1f9e0-c3ec-ec84-c9c9-8bfb0cd5de3d

- name: Rescan one or all established sessions to discover new targets (omit target for all sessions)
  community.general.open_iscsi:
    rescan: true
    target: iqn.1986-03.com.sun:02:f8c1f9e0-c3ec-ec84-c9c9-8bfb0cd5de3d

