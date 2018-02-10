So: you have several domains names, each of which is pointing to the same machine. TCP ports 80 and 443 are quite the commodity: you only have one of each. The only way to support multiple sites in this situation is to have a web server (or some sort of proxy server) that's responsible for listening on those ports, taking a look at the domain names being visited, and forwarding the traffic accordingly.

The snap defaults to using ports 80 and 443, but if you're in the above situation, fear not: you can forward traffic to Nextcloud just like you do for your other sites. The first thing to do is get your snap listening somewhere _other_ than those two ports. There are two ways to do this:

1. Simply request that the snap listen on other ports
2. Isolate the snap in another network (another machine, perhaps a VM or container)

We'll use (1) here since it's easy, and it's easy to apply the lessons learned to (2) anyway.

So let's change the snap ports away from 80 for HTTP and 443 for HTTP, to 81 and 444, respectively:

    $ sudo snap set nextcloud ports.http=81 ports.https=444

The next step depends on the proxy software you're using.

# haproxy
# nginx
# apache