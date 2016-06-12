Please edit this page to submit your hack proposal.

# takeoff

The idea behind takeoff is to verify device state prior to bringing into, or returning a device to service. Thinking provisioning or post maintenance. The idea is to create a unittest like interaction with a device to verify that everything is up as expected. For example:

1. Verify interface state - are they up? Free from errors?
1. Is BGP up and peering correctly?
1. Are the linecards up and healthy
1. Are the power supplies online and healthy?
1. Are there any bad syslog messages?
1. Can we ping the box?
1. WISHLIST: If we send traffic through it, does it pass (maybe something crazy like netnorad against it?) static lsps etc...
 

contacts: chris woodfield: https://www.facebook.com/cwoodfield, peter hoose: https://www.facebook.com/phoose
fb group: https://www.facebook.com/groups/1744539052453086/


# NicInfo Hacking

NicInfo is an open source, command-line RDAP client. RDAP, the Registration Data Access Protocol, is a REST/JSON-based replacement for Whois, standardized by the IETF in 2015. There are several RFCs for RDAP, but the two that you really need to read are [RFC 7482](https://tools.ietf.org/html/rfc7482), describing how to query an RDAP service, and [RFC 7483](https://tools.ietf.org/html/rfc7483), which shows the JSON responses.

All five RIRs plus Nic.CZ (the .CZ TLD operator) run RDAP servers.  And ARIN runs a "bootstrap service", which will redirect queries to the appropriate place: just send queries to `https://rdap.arin.net/bootstrap`.

**Hacking NicInfo** The code for NicInfo can be found on GitHub [here](https://github.com/arineng/nicinfo). The `master` branch is where mainline development is conducted, and pull requests are accepted in the `contrib` branch. NicInfo is written entirely in Ruby.

Besides editing the Ruby code, it is also possible to embed NicInfo into other commands for other hacks. The `--json` option directly outputs the RDAP JSON so that other programs can evaluate the JSON directly (that is NicInfo does the HTTP GET, follows redirects, and does caching but not much more). There is also the `--jv` option to output a specific JSON value.

**Possible Hacks** Any idea is welcome, but here are a couple to help get the juices going.

1. Take the hops listed in a traceroute, and lookup the network containing network via RDAP. One possible way to implement this would be to use the [Ruby NMAP gem](http://www.rubydoc.info/gems/ruby-nmap/Nmap/Traceroute). A pure, though rough, pure-Ruby implementation of traceroute can be found [here](https://code.google.com/archive/p/rubyroute/source/default/source).
2. The RIPEStat service as a [REST/JSON API](https://stat.ripe.net/docs/data_api) that has useful queries that could be used to add additional features to NicInfo. One such idea is to lookup a client's own IP address, and then query RDAP for the containing network.
3. Integration with a local router. Some routers have REST APIs (see http://www.cisco.com/c/en/us/td/docs/routers/csr1000/software/restapi/restapi.html). Or scripts that log into the routers could invoke NicInfo. One possible idea is to find the registration information for an AS that is the origin of a particular route.
4. Convert network ranges to CIDR. [This GitHub issue](https://github.com/arineng/nicinfo/issues/14) is a request to show networks by CIDR instead of just ranges. The trick to this one is to remember that not all network registrations fall neatly on a single CIDR boundary, and therefore might have to be broken up into multiple CIDR blocks.
5. Apparently [the .deb file for NicInfo does not work](https://github.com/arineng/nicinfo/issues/16). Fixing this would be a help.
6. Believe it or not, NicInfo does not have a Rake file. The addition of even a basic Rake file to run the tests would be helpful.


# GitHub Pull request Instructions
https://help.github.com/articles/using-pull-requests/
 