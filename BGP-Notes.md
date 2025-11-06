* It’s used to exchange routing and reachability information between Autonomous Systems (ASes).

* Type: Path Vector Protocol (not distance-vector or link-state).

* Purpose: Determines the best path to reach external networks based on policies, not just metrics.

* Standard: BGPv4 (RFC 4271).

***


## Basic BGP Configuration Steps

1. Enable BGP and assign an AS number

`router bgp <local-AS>`

2. Define BGP neighbors (peers):

`neighbor <ip-address> remote-as <AS-number>`

3. Advertise networks (must exist in routing table):

`network <network> mask <subnet-mask>`

4. (Optional) Redistribute routes from other protocols:

`redistribute ospf 1`
`redistribute static`

***

## Example Configurations

**Router A (AS 65001)**

`router bgp 65001`

`neighbor 10.1.1.2 remote-as 65002`

`network 192.168.1.0 mask 255.255.255.0`

**Router B (AS 65002)**

`router bgp 65002`

`neighbor 10.1.1.1 remote-as 65001`

`network 192.168.2.0 mask 255.255.255.0`


