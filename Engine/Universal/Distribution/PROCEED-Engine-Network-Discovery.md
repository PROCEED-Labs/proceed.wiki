## mDNS Discovery

- the discovery of an engine is done with [multicast DNS](https://tools.ietf.org/html/rfc6762) (bonjour and avahi are implementations of the mDNS specification) in the local network
- as a result every engine offers on port 5353 a small DNS server (and DNS cache) that answers multicast requests for the _service type_: `_proceed._tcp`
  - requests are sent to: `MAC 01:00:5E:00:00:FB, IP 224.0.0.251 , UDP port 5353`
  - Linux Cmd: `avahi-browse -vrt _proceed._tcp`
- every engine chooses a different _hostname_ to publish
  - the hostname is given in the mDNS answer
  - can be resolved, e.g. with: `avahi-resolve -n4 <hostname>.local`

- [DNS Service Discovery](https://tools.ietf.org/html/rfc6763) is not yet used in the PROCEED Engine, but can be used later to send additional information inside the DNS Body (with a txt record)

![Discovery_Engine_and_Capabilities_Sequence_Dia](uploads/d60fe4ccd0a7cce16cba12d01fed2794/Discovery_Engine_and_Capabilities_Sequence_Dia.png)