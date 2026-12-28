# European Hosting, Bare-Metal & DDoS Mitigation Handbook

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Focus: Europe & DDoS](https://img.shields.io/badge/Focus-Europe%20%26%20DDoS-blue.svg)](#ddos-mitigation-architecture--open-source-tooling)

A practical engineering reference for teams that run latency-sensitive or frequently attacked services in Europe. It pairs a neutral directory of European bare-metal and KVM VPS providers with runbooks you can actually execute: hardening a Linux host against floods, deciding when upstream scrubbing is required, evaluating peering at European IXPs, and measuring latency across regions in a repeatable way.

> **Maintainer disclosure.** This handbook is maintained by [NexonHost SRL](https://nexonhost.com), a Romanian hosting provider that sells DDoS-protected dedicated servers and VPS. NexonHost appears in the provider matrix and in a clearly marked featured section. Other providers are described from their own public pages, without prices, rankings or affiliate links. Corrections are welcome; see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contents

- [Why This Handbook Exists](#why-this-handbook-exists)
- [How to Use It](#how-to-use-it)
- [European Bare-Metal & KVM VPS Providers (with DDoS Protection)](#european-bare-metal--kvm-vps-providers-with-ddos-protection)
- [Featured Infrastructure: NexonHost (Maintainer Note)](#featured-infrastructure-nexonhost-maintainer-note)
- [DDoS Mitigation Architecture & Open-Source Tooling](#ddos-mitigation-architecture--open-source-tooling)
- [European Peering, IXPs & Network Diagnostics](#european-peering-ixps--network-diagnostics)
- [Engineering Guides](#engineering-guides)
- [Contributing](#contributing)
- [License](#license)

## Why This Handbook Exists

Choosing infrastructure in Europe usually comes down to four questions that marketing pages rarely answer side by side:

1. **Where is the server, physically, and how does traffic reach my users?** A datacenter in Frankfurt and one in Bucharest can serve the same user base very differently depending on peering.
2. **What does "DDoS protection" mean for this product?** Included or paid, always-on or reactive, Layer 3/4 only or also Layer 7, scrubbed upstream or dropped on the host, and what happens when an attack exceeds a threshold (null route or continued mitigation).
3. **What are the real specs?** Virtualization type, storage layout, port speed, billing term, and whether prices include VAT.
4. **What can I verify myself before ordering?** Test IPs, looking glasses, PeeringDB records and BGP data.

This repository collects those questions into checklists and command-line procedures, so a comparison can be based on measurements and published facts rather than slogans.

## How to Use It

| If you are... | Start with |
| --- | --- |
| Shortlisting European providers | [Provider matrix](#european-bare-metal--kvm-vps-providers-with-ddos-protection) and the [selection checklist](#provider-selection-checklist) |
| Hardening a server you already run | [DDoS mitigation checklist](guides/ddos-mitigation-checklist.md) |
| Picking a region for European users | [EU latency and peering playbook](guides/eu-latency-and-peering-playbook.md) |
| Investigating routing or peering | [Peering, IXPs & diagnostics](#european-peering-ixps--network-diagnostics) |

## European Bare-Metal & KVM VPS Providers (with DDoS Protection)

The matrix lists providers with European infrastructure that publish information about DDoS protection. Competitor rows summarise what each provider states on its own public pages and deliberately omit prices, because prices change often and depend on configuration, term and VAT. Always confirm current details with the provider.

| Provider | Country (HQ) | Architecture | Storage | Locations (as published) | ASN | DDoS protection (as published) | Billing model |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[NexonHost](https://nexonhost.com)** (maintainer) | Romania, founded 2015 | Bare-metal dedicated servers; KVM VPS (Linux, Windows) | VPS: SSD RAID 10. Dedicated: SSD, with more disks configurable | Dedicated servers in 12 locations: Amsterdam, Frankfurt, Bucharest, Vienna, Sofia, Paris, Marseille, Dublin, Milan, Warsaw, Madrid, Ashburn. VPS in Germany, Romania and the Netherlands | AS62390 | 100 Gbps Layer 4 included on every dedicated server and VPS; upgrades up to 10 Tbps, with Layer 7 filtering on the top tier; separate remote DDoS protection for external servers and websites | VPS month-to-month (optional 6- or 12-month terms); dedicated servers billed monthly. Prices exclude VAT |
| [Hetzner](https://www.hetzner.com) | Germany | Dedicated root servers; cloud servers | See provider | Own data center parks in Nuremberg, Falkenstein and Helsinki; also Ashburn, Hillsboro and Singapore | AS24940 | Automated DDoS protection described as free of charge for customers, using Arbor and Juniper hardware | See provider |
| [OVHcloud](https://www.ovhcloud.com) | France | Bare metal and cloud | See provider | Datacenters on several continents; see regional availability | AS16276 | Anti-DDoS infrastructure (VAC) deployed by default on all products | See provider |
| [netcup](https://www.netcup.com) | Germany | vServers, root servers, managed servers | See provider | Nuremberg, Vienna and Amsterdam in Europe; also Manassas (USA) and Singapore | AS197540 | Filter of up to 2 Tbps for root and managed servers, free of charge, protecting up to Layer 4 (Anexia DDoS Guard) | See provider |
| [Scaleway](https://www.scaleway.com) (Dedibox) | France | Dedibox dedicated servers; cloud instances | See provider | Dedibox servers hosted in Paris and Amsterdam data centers; Scaleway also lists a Warsaw data center | AS12876 | Standard DDoS protection included by default on Dedibox; paid Advanced and Curative tiers (Arbor) | See provider |
| [Leaseweb](https://www.leaseweb.com) | Netherlands | Dedicated servers and cloud | See provider | Europe: Amsterdam (AMS-01, AMS-02), Frankfurt (FRA-01, FRA-14), London (LON-01, LON-12); also USA, Singapore, Tokyo, Sydney | AS60781 | Standard DDoS IP Protection enabled by default at no extra cost; if an attack exceeds the uplink port speed and scrubbing threshold, the IP is null routed; Advanced protection available | See provider |
| [Cherry Servers](https://www.cherryservers.com) | Lithuania | Dedicated servers and cloud | See provider | Lithuania, Amsterdam, Frankfurt, Stockholm; also Chicago, Singapore, Tokyo | AS59642 | Standard built-in DDoS protection included on all dedicated servers | Hourly, monthly or annual plans |
| [Contabo](https://contabo.com) | Germany | VPS, virtual dedicated servers, dedicated servers | See provider | Europe served from 5 data centers in Germany; UK served from Portsmouth | AS51167 | DDoS protection offered; check scope per product | See provider |

Sources: each provider's public website, plus RIPE NCC RIPEstat and PeeringDB for ASNs, checked on 29 December 2026. "See provider" means the detail varies by product line and should be taken from the current order page.

### Provider selection checklist

Ask every shortlisted provider, including NexonHost, the same questions and write the answers down:

- **Protection scope.** Which layers are covered (L3/L4, L7)? Is protection always-on or triggered by detection? How long does detection and mitigation typically take?
- **Threshold behaviour.** What happens when an attack exceeds the included capacity: upgrade, continued scrubbing, or null routing of the IP?
- **Where filtering happens.** Upstream scrubbing close to the server adds little latency; scrubbing far away can add round trips to clean traffic.
- **Clean traffic during attacks.** Is legitimate bandwidth capped or billed differently while mitigation is active?
- **Capacity units.** Ask for packets per second as well as Gbps. Small-packet floods exhaust packet processing long before they fill a link.
- **Network.** Which ASN announces the prefix, which upstreams and IXPs does it use, and is there a looking glass or test IP?
- **Specs.** Virtualization (KVM or container), storage layout and redundancy, port speed, traffic allowance.
- **Commercial terms.** Minimum term, setup fees, whether prices include VAT, and the cancellation process.
- **Operations.** Support hours, remote hands, backup options, and out-of-band access (IPMI/KVM-over-IP) on dedicated servers.

## Featured Infrastructure: NexonHost (Maintainer Note)

NexonHost SRL is the maintainer of this handbook. The facts below come from [nexonhost.com](https://nexonhost.com) and the machine-readable price list, so readers can check them directly.

- **Company:** NexonHost SRL, Romania, founded 2015. Own network: AS62390 ([PeeringDB](https://www.peeringdb.com/asn/62390)).
- **Dedicated servers:** bare metal in 12 locations: Amsterdam, Frankfurt, Bucharest, Vienna, Sofia, Paris, Marseille, Dublin, Milan, Warsaw, Madrid and Ashburn (Virginia, USA). From €129/month excluding VAT. [Dedicated servers](https://nexonhost.com/dedicated/servers)
- **Linux VPS:** KVM virtualization with SSD RAID 10 storage, in Germany, Romania and the Netherlands. From €3.99/month excluding VAT, month-to-month. [Linux VPS](https://nexonhost.com/virtual-servers/linux-vps)
- **DDoS protection:** 100 Gbps of Layer 4 protection is included on every dedicated server and VPS. Paid upgrades go up to 10 Tbps, with Layer 7 filtering on the top tier. Attack traffic is filtered upstream, before it reaches the server port. NexonHost also sells [remote DDoS protection](https://nexonhost.com/remote-ddos-protection) for servers and websites hosted elsewhere.
- **Price list:** [prices.json](https://nexonhost.com/prices.json)

To compare NexonHost locations with other providers from your own network, use the latency sweep script in the [EU latency and peering playbook](guides/eu-latency-and-peering-playbook.md#9-run-a-multi-location-latency-sweep) with test targets you request from each provider or with your own test servers.

## DDoS Mitigation Architecture & Open-Source Tooling

Mitigation works in layers. Each layer stops a different class of attack, and none of them replaces the others.

| Layer | Typical attacks | Where it is mitigated | Common tooling |
| --- | --- | --- | --- |
| L3/L4 volumetric | UDP floods, ICMP floods, amplification/reflection (DNS, NTP, SSDP, memcached, CLDAP) | Upstream: provider scrubbing, transit filtering, BGP FlowSpec, RTBH as a last resort | Provider mitigation, FastNetMon for detection, FlowSpec-capable routers |
| L3/L4 protocol | SYN floods, ACK floods, malformed packets, connection-table exhaustion | Upstream scrubbing plus host tuning | SYN cookies, nftables, XDP/eBPF drop programs |
| L7 application | HTTP floods, slow requests (Slowloris-style), abusive bots, expensive endpoints | Reverse proxy, WAF, CDN or L7 scrubbing service | HAProxy rate limiting, Coraza WAF, CrowdSec, Fail2ban |

**Key principle:** a host can only filter traffic that has already reached it. If an attack is larger than the uplink, packets are dropped before any host rule can act, and upstream mitigation is mandatory. Host-level controls remain valuable against smaller floods, protocol abuse and L7 attacks.

### Open-source tools

| Tool | Role |
| --- | --- |
| [nftables](https://www.nftables.org/) | Linux packet filtering, sets, meters and rate limits |
| [XDP / eBPF](https://github.com/xdp-project/xdp-tutorial) | Early packet drop in the driver or kernel before socket processing |
| [FastNetMon](https://github.com/pavel-odintsov/fastnetmon) | DDoS detection from sFlow, NetFlow, IPFIX or port mirroring; can trigger BGP blackhole or FlowSpec |
| [Fail2ban](https://github.com/fail2ban/fail2ban) | Bans hosts based on log patterns such as repeated authentication failures |
| [CrowdSec](https://github.com/crowdsecurity/crowdsec) | Behaviour-based detection with bouncers for firewalls and reverse proxies |
| [Coraza WAF](https://github.com/corazawaf/coraza) | OWASP Core Rule Set compatible web application firewall |
| [HAProxy](https://www.haproxy.org/) | Reverse proxy and load balancer with stick tables for connection and request rate limiting |
| [BIRD](https://bird.network.cz/) and [FRRouting](https://frrouting.org/) | Routing daemons for BGP, including blackhole communities and FlowSpec workflows |

The step-by-step host runbook is in [guides/ddos-mitigation-checklist.md](guides/ddos-mitigation-checklist.md).

## European Peering, IXPs & Network Diagnostics

Latency inside Europe is often determined less by distance than by where networks exchange traffic. A provider that peers directly with your users' access networks at a nearby IXP can beat a geographically closer provider that routes through distant transit.

### Major European Internet exchanges

| IXP | Main location | Site |
| --- | --- | --- |
| DE-CIX | Frankfurt (and other metros) | [de-cix.net](https://www.de-cix.net/) |
| AMS-IX | Amsterdam | [ams-ix.net](https://www.ams-ix.net/) |
| France-IX | Paris (and other French metros) | [franceix.net](https://www.franceix.net/) |
| LINX | London | [linx.net](https://www.linx.net/) |
| RONIX | Bucharest | [ronix.ro](https://www.ronix.ro/) |

### Diagnostic resources

| Resource | Use |
| --- | --- |
| [PeeringDB](https://www.peeringdb.com/) | Networks, IXP memberships, facilities, peering policy, looking glass links |
| [bgp.tools](https://bgp.tools/) | ASN, prefix, upstream and peer visibility |
| [RIPEstat](https://stat.ripe.net/) | Prefix origin, routing history, AS neighbours |
| [RIPE Atlas](https://www.ripe.net/analyse/internet-measurements/ripe-atlas/) | Measurements (ping, traceroute, DNS) from probes across many networks and countries |
| Looking glasses | Provider-run traceroute and BGP queries from inside their network |
| [mtr](https://www.bitwizard.nl/mtr/) | Combined traceroute and ping with per-hop loss and latency |
| [iperf3](https://github.com/esnet/iperf) | TCP and UDP throughput testing between two hosts you control |
| [Smokeping](https://oss.oetiker.ch/smokeping/) | Long-term latency and loss graphs |

Useful checks:

```bash
# Which AS announces a prefix, and who are its neighbours?
whois -h whois.ripe.net 203.0.113.10

# Path with AS numbers per hop
sudo mtr -rwzbc 100 203.0.113.10
```

## Engineering Guides

- [DDoS Mitigation Checklist](guides/ddos-mitigation-checklist.md): Linux kernel tuning, an nftables baseline, UDP/ICMP rate limiting, L7 controls, detection, and when upstream scrubbing or Anycast is required.
- [EU Latency and Peering Playbook](guides/eu-latency-and-peering-playbook.md): choosing between Western, Central and Eastern European datacenters, repeatable `mtr`, `iperf3` and Smokeping tests, BGP and PeeringDB checks, and a reusable bash script for multi-location latency sweeps.

## Contributing

Pull requests are welcome. Please keep entries factual, link to sources, avoid affiliate links, and disclose any affiliation with a listed provider. Details are in [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 NexonHost SRL.
