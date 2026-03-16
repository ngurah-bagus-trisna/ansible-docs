> MODULE [1mcommunity.general.mqtt[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/mqtt.py)

  Publish a message on an MQTT topic.

[1mOPTIONS[0m (red indicates it is required):

   ca_cert  The path to the Certificate Authority certificate files
            that are to be treated as trusted by this client. If this
            is the only option given then the client will operate in a
            similar manner to a web browser. That is to say it will
            require the broker to have a certificate signed by the
            Certificate Authorities in ca_certs and will communicate
            using TLS v1, but will not attempt any form of
            authentication. This provides basic network encryption but
            may not be sufficient depending on how the broker is
            configured.
        aliases: [ca_certs]
        default: null
        type: path

   client_cert  The path pointing to the PEM encoded client
                certificate. If this is not None it will be used as
                client information for TLS based authentication.
                Support for this feature is broker dependent.
        aliases: [certfile]
        default: null
        type: path

   client_id  MQTT client identifier.
              If not specified, a value `hostname + pid' will be used.
        default: null
        type: str

   client_key  The path pointing to the PEM encoded client private
               key. If this is not None it will be used as client
               information for TLS based authentication. Support for
               this feature is broker dependent.
        aliases: [keyfile]
        default: null
        type: path

   password  Password for `username' to authenticate against the
             broker.
        default: null
        type: str

   [1mpayload[0m  Payload. The special string `"None"' may be used to send a
            NULL (that is, empty) payload which is useful to simply
            notify with the `topic' or to clear previously retained
            messages.
        type: str

   port    MQTT broker port number.
        default: 1883
        type: int

   qos     QoS (Quality of Service).
        choices: ['0', '1', '2']
        default: '0'
        type: str

   retain  Setting this flag causes the broker to retain (in other
           words keep) the message so that applications that
           subsequently subscribe to the topic can received the last
           retained message immediately.
        default: false
        type: bool

   server  MQTT broker address/name.
        default: localhost
        type: str

   tls_version  Specifies the version of the SSL/TLS protocol to be
                used.
                By default (if the python version supports it) the
                highest TLS version is detected. If unavailable, TLS
                v1 is used.
        choices: [tlsv1.1, tlsv1.2]
        default: null
        type: str

   [1mtopic[0m   MQTT topic name.
        type: str

   username  Username to authenticate against the broker.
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

[1mNOTES:[0m
      * This module requires a connection to an MQTT broker such
        as Mosquitto http://mosquitto.org and the [4mPaho[0m
        `mqtt' Python client
        (https://pypi.org/project/paho-mqtt/).

[1mREQUIREMENTS:[0m  mosquitto


[1mAUTHOR[0m: Jan-Piet Mens (@jpmens)

[1mEXAMPLES:[0m
- name: Publish a message on an MQTT topic
  community.general.mqtt:
    topic: 'service/ansible/{{ ansible_hostname }}'
    payload: 'Hello at {{ ansible_date_time.iso8601 }}'
    qos: 0
    retain: false
    client_id: ans001
  delegate_to: localhost

