> MODULE [1mcommunity.general.nginx_status_info[0m (/home/shezen/.ansible/collections/ansible_collections/community/general/plugins/modules/nginx_status_info.py)

  Gathers information from nginx from an URL having `stub_status'
  enabled.

[1mOPTIONS[0m (red indicates it is required):

   timeout  HTTP connection timeout in seconds.
        default: 10
        type: int

   [1murl[0m     URL of the nginx status.
        type: str

[1mATTRIBUTES:[0m

        [4mcheck_mode:[0m
        description: Can run in `check_mode' and return changed status prediction without
          modifying target.
        details:
        - This action does not modify state.
        support: full

        [4mdiff_mode:[0m
        description: Will return details on what has changed (or possibly needs changing in
          `check_mode'), when in diff mode.
        details:
        - This action does not modify state.
        support: N/A

[1mNOTES:[0m
      * See
        http://nginx.org/en/docs/http/ngx_http_stub_status_module.html
        for more information.

[1mAUTHOR[0m: René Moser (@resmo)

[1mEXAMPLES:[0m
# Gather status info from nginx on localhost
- name: Get current http stats
  community.general.nginx_status_info:
    url: http://localhost/nginx_status
  register: result

# Gather status info from nginx on localhost with a custom timeout of 20 seconds
- name: Get current http stats
  community.general.nginx_status_info:
    url: http://localhost/nginx_status
    timeout: 20
  register: result

[1mRETURN VALUES:[0m

   accepts  The total number of accepted client connections.
        returned: success
        sample: 81769947
        type: int

   active_connections  Active connections.
        returned: success
        sample: 2340
        type: int

   data    HTTP response as is.
        returned: success
        sample: "Active connections: 2340 \nserver accepts handled requests\n 81769947 81769947
          144332345 \nReading: 0 Writing: 241 Waiting: 2092 \n"
        type: str

   handled  The total number of handled connections. Generally, the
            parameter value is the same as accepts unless some
            resource limits have been reached.
        returned: success
        sample: 81769947
        type: int

   reading  The current number of connections where nginx is reading
            the request header.
        returned: success
        sample: 0
        type: int

   requests  The total number of client requests.
        returned: success
        sample: 144332345
        type: int

   waiting  The current number of idle client connections waiting for
            a request.
        returned: success
        sample: 2092
        type: int

   writing  The current number of connections where nginx is writing
            the response back to the client.
        returned: success
        sample: 241
        type: int

