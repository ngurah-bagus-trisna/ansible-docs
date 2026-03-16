> MODULE [1mcommunity.general.irc[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/irc.py)

  Send a message to an IRC channel or a nick. This is a very
  simplistic implementation.

[1mOPTIONS[0m (red indicates it is required):

   channel  Channel name. One of nick_to or channel needs to be set.
            When both are set, the message will be sent to both of
            them.
        default: null
        type: str

   color   Text color for the message.
        aliases: [colour]
        choices: [none, white, black, blue, green, red, brown, purple, orange, yellow, light_green,
          teal, light_cyan, light_blue, pink, gray, light_gray]
        default: none
        type: str

   key     Channel key.
        default: null
        type: str

   [1mmsg[0m     The message body.
        type: str

   nick    Nickname to send the message from. May be shortened,
           depending on server's NICKLEN setting.
        default: ansible
        type: str

   nick_to  A list of nicknames to send the message to. One of nick_to
            or channel needs to be set. When both are defined, the
            message will be sent to both of them.
        default: null
        elements: str
        type: list

   part    Designates whether user should part from channel after
           sending message or not. Useful for when using a mock bot
           and not wanting join/parts between messages.
        default: true
        type: bool

   passwd  Server password.
        default: null
        type: str

   port    IRC server port number.
        default: 6667
        type: int

   server  IRC server name/address.
        default: localhost
        type: str

   style   Text style for the message. Note italic does not work on
           some clients.
        choices: [bold, underline, reverse, italic, none]
        default: none
        type: str

   timeout  Timeout to use while waiting for successful registration
            and join messages, this is to prevent an endless loop.
        default: 30
        type: int

   topic   Set the channel topic.
        default: null
        type: str

   use_tls  Designates whether TLS/SSL should be used when connecting
            to the IRC server.
            `use_tls' is available since community.general 8.1.0,
            before the option was exlusively called `use_ssl'. The
            latter is now an alias of `use_tls'.
            [1mNote:[0m for security reasons, you should always set
            `use_tls=true' and `validate_certs=true' whenever
            possible.
            The default of this option changed to `true' in
            community.general 10.0.0.
        aliases: [use_ssl]
        default: true
        type: bool

   validate_certs  If set to `false', the SSL certificates will not be
                   validated.
                   This should always be set to `true'. Using `false'
                   is unsafe and should only be done if the network
                   between between Ansible and the IRC server is known
                   to be safe.
                   [1mNote:[0m for security reasons, you should
                   always set `use_tls=true' and `validate_certs=true'
                   whenever possible.
                   The default of this option changed to `true' in
                   community.general 10.0.0.
        default: true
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

[1mREQUIREMENTS:[0m  socket


[1mAUTHOR[0m: Jan-Piet Mens (@jpmens), Matt Martz (@sivel)

[1mEXAMPLES:[0m
- name: Send a message to an IRC channel from nick ansible
  community.general.irc:
    server: irc.example.net
    use_tls: true
    validate_certs: true
    channel: #t1
    msg: Hello world

- name: Send a message to an IRC channel
  local_action:
    module: irc
    port: 6669
    server: irc.example.net
    use_tls: true
    validate_certs: true
    channel: #t1
    msg: 'All finished at {{ ansible_date_time.iso8601 }}'
    color: red
    nick: ansibleIRC

- name: Send a message to an IRC channel
  local_action:
    module: irc
    port: 6669
    server: irc.example.net
    use_tls: true
    validate_certs: true
    channel: #t1
    nick_to:
      - nick1
      - nick2
    msg: 'All finished at {{ ansible_date_time.iso8601 }}'
    color: red
    nick: ansibleIRC

