* It’s used to exchange routing and reachability information between Autonomous Systems (ASes).

* Type: Path Vector Protocol (not distance-vector or link-state).

* Purpose: Determines the best path to reach external networks based on policies, not just metrics.

* Standard: BGPv4 (RFC 4271).

***


## Basic BGP Configuration Steps

1. Enable BGP and assign an AS number
`router bgp <local-AS>`