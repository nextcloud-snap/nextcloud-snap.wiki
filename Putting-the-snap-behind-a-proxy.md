So: you have several domains names, each of which is pointing to the same machine. TCP ports 80 and 443 are quite the commodity: you only have one of each. The only way to support multiple sites in this situation is to have a web server (or some sort of proxy server) that's responsible for listening on those ports, taking a look at the domain names being visited, and forwarding the traffic accordingly.

The snap defaults to using ports 80 and 443, but if you're in the above situation, fear not: you can forward traffic to Nextcloud just like you do for your other sites. The first thing to do is get your snap listening somewhere _other_ than those two ports. There are two ways to do this:

1. Simply request that the snap listen on other ports
2. Isolate the snap in another network (another machine, perhaps a VM or container)

We'll use (1) here since it's easy, and it's easy to apply the lessons learned to (2) anyway.

So let's change the snap ports away from 80 for HTTP and 443 for HTTP, to 81 and 444, respectively:

    $ sudo snap set nextcloud ports.http=81 ports.https=444

The next step depends on the proxy software you're using.

# HAProxy

HAProxy is the author's favorite: easy to setup, and doesn't require itself to terminate SSL connections, leaving the snap to function just as well as it does on its own.

First, define a backend for both HTTP and HTTPS connections to the snap:

```
backend nextcloud-http
        mode http
        balance roundrobin
        option forwardfor
        option httpchk HEAD / HTTP/1.1\r\nHost:localhost
        server nextcloud 127.0.0.1:81 check

backend nextcloud-https
        mode tcp
        balance roundrobin
        option forwardfor
        option httpchk HEAD / HTTP/1.1\r\nHost:localhost
        option ssl-hello-chk
        server nextcloud 127.0.0.1:444 check
```

Now make sure the HTTP and HTTPS frontends forward traffic to the backends accordingly:

```
frontend http
        bind *:80
        mode http

        acl host_nextcloud hdr(host) -i <domain name>
        use_backend nextcloud-http if host_nextcloud

frontend https
        bind *:443
        mode tcp

        tcp-request inspect-delay 5s
        tcp-request content accept if { req_ssl_hello_type 1 }

        acl host_nextcloud req_ssl_sni -i <domain name>
        use_backend nextcloud-https if host_nextcloud
```

That's it. You can continue to use `nextcloud.enable-https` as normal, and it'll still managed your Let's Encrypt certificate for you as always.

# NGINX

The author is not an NGINX pro and would be happy to be corrected, but it seems that NGINX requires itself to terminate SSL connections. This means that the snap can no longer manage Let's Encrypt certificates for you: you must have the certificates managed by the proxy. So, no need to run `nextcloud.enable-https` at all unless you want the connection from the proxy to the snap to also be encrypted (a valid use-case, but one we won't cover here). This means that the snap will only be listening on port 81.

Proxying in this situation is pretty easy. For HTTP only, use something like this:

```
server {
        listen 80;

        # If you want to also support ipv6
        listen [::]:80;

        server_name <domain name>;

        location / {
                proxy_pass_header   Server;
                proxy_set_header    Host $host;
                proxy_set_header    X-Real-IP $remote_addr;
                proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header    X-Forwarded-Proto $scheme;
                proxy_pass http://127.0.0.1:81;
        }
}
```

If you also want SSL support (again, remember that you must manage your own certificates in this situation), include a server definition like the following:

```
server {
        listen 443 ssl;

        # If you want to also support ipv6
        listen [::]:443 ssl;

        server_name <domain name>;

        ssl_certificate     /etc/ssl/certs/server.crt;
        ssl_certificate_key /etc/ssl/certs/server.key;

        location / {
                proxy_pass_header   Server;
                proxy_set_header    Host $host;
                proxy_set_header    X-Real-IP $remote_addr;
                proxy_set_header    X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header    X-Forwarded-Proto $scheme;
                proxy_pass http://127.0.0.1:81;
        }
}
```

# apache