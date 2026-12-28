# DDoS Mitigation Checklist for Linux Hosts and Networks

A runbook for preparing a Linux server, and the network in front of it, for denial-of-service attacks. It covers what the host can do on its own, how to configure it safely, and the point at which only upstream mitigation helps.

Commands assume a systemd-based distribution such as Debian, Ubuntu, AlmaLinux or Rocky Linux, and require root or `sudo`. Test every change on a staging host first, and keep out-of-band console access available in case a firewall rule locks you out.

## Contents

- [1. Before an incident: know your baseline](#1-before-an-incident-know-your-baseline)
- [2. Decide where mitigation must happen](#2-decide-where-mitigation-must-happen)
- [3. Kernel tuning: SYN cookies and connection tracking](#3-kernel-tuning-syn-cookies-and-connection-tracking)
- [4. nftables baseline ruleset](#4-nftables-baseline-ruleset)
- [5. Rate-limiting UDP and ICMP](#5-rate-limiting-udp-and-icmp)
- [6. Early drops with XDP/eBPF](#6-early-drops-with-xdpebpf)
- [7. Layer 7: reverse proxy, WAF and abuse controls](#7-layer-7-reverse-proxy-waf-and-abuse-controls)
- [8. Detection and alerting](#8-detection-and-alerting)
- [9. Network-level options: RTBH and FlowSpec](#9-network-level-options-rtbh-and-flowspec)
- [10. Incident checklist](#10-incident-checklist)
- [11. After the incident](#11-after-the-incident)

## 1. Before an incident: know your baseline

You cannot recognise abnormal traffic if you do not know what normal looks like.

- Record normal packets per second (pps), bits per second, concurrent connections and requests per second, per service, for at least a week including peak hours.
- List every listening service and port, and close what is not needed:

```bash
sudo ss -lntup
```

- Note your uplink speed and the provider's DDoS policy: included capacity, layers covered, detection mode, and whether the IP is null routed above a threshold.
- Keep provider support contacts, your account details and out-of-band console access documented offline.
- Make sure time is synchronised (`timedatectl`) so logs from the host, proxy and provider can be correlated.
- Keep configuration in version control and keep backups off the attacked host.

## 2. Decide where mitigation must happen

| Situation | Host-level controls | Upstream scrubbing / provider mitigation | Anycast or distributed edge |
| --- | --- | --- | --- |
| Small floods below uplink capacity | Useful: drop, rate-limit, tune | Optional | Not required |
| Attack larger than the uplink (link saturated) | Cannot help: packets are dropped before they reach the host | **Required** | Helpful for spreading load |
| SYN floods and connection-table exhaustion within capacity | Useful: SYN cookies, backlog tuning, nftables | Helpful | Optional |
| Reflection/amplification floods | Limited: can drop unwanted UDP sources | **Required** for large volumes | Helpful |
| HTTP floods and abusive bots | Useful: proxy limits, WAF, caching | L7-capable scrubbing or proxy helps | Helpful, especially with caching |
| Globally distributed attack against a public service | Useful as last line | Required | Strong fit: absorbs traffic at many sites |

Rule of thumb: if interface counters or provider graphs show the link is full, stop tuning the host and contact the provider or mitigation service. Host rules only see traffic that survived the congested link.

Check whether drops happen on the host or upstream:

```bash
# Interface counters, including drops and errors
ip -s link show

# NIC statistics (driver dependent)
ethtool -S eth0 | grep -iE 'drop|discard|error|miss'

# Softnet drops per CPU
cat /proc/net/softnet_stat
```

## 3. Kernel tuning: SYN cookies and connection tracking

Create a dedicated file so settings are easy to review and revert:

```bash
sudoedit /etc/sysctl.d/90-ddos-hardening.conf
```

Starting point (review each value for your workload):

```ini
# Send SYN cookies when the SYN backlog is full, instead of dropping new connections
net.ipv4.tcp_syncookies = 1

# Larger queues for incoming connections and unprocessed packets
net.ipv4.tcp_max_syn_backlog = 8192
net.core.somaxconn = 4096
net.core.netdev_max_backlog = 16384

# Do not accept source-routed packets
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0
net.ipv6.conf.all.accept_source_route = 0

# Reverse path filtering: drop packets arriving on an interface
# that would not be used to reach the source. Use loose mode (2)
# on asymmetric routing setups.
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# Ignore ICMP redirects and broadcast pings
net.ipv4.conf.all.accept_redirects = 0
net.ipv6.conf.all.accept_redirects = 0
net.ipv4.icmp_echo_ignore_broadcasts = 1

# Log packets with impossible source addresses
net.ipv4.conf.all.log_martians = 1
```

Apply and verify:

```bash
sudo sysctl --system
sysctl net.ipv4.tcp_syncookies net.ipv4.tcp_max_syn_backlog net.core.somaxconn
```

Notes:

- SYN cookies protect the handshake queue, but they disable some TCP options for connections established through a cookie. They are a fallback under pressure, not a replacement for upstream filtering.
- The application must also raise its own listen backlog; a large `somaxconn` only sets the upper limit.

### Connection tracking (conntrack)

Stateful firewalls and NAT keep a table of connections. Floods that create many short-lived or half-open connections can fill it, after which new connections are dropped.

```bash
# Current usage and limit (module must be loaded)
sudo sysctl net.netfilter.nf_conntrack_count net.netfilter.nf_conntrack_max

# Watch for table-full messages
sudo dmesg -T | grep -i conntrack
sudo journalctl -k | grep -i 'nf_conntrack: table full'
```

If the table fills during legitimate peaks, raise the limit in the same sysctl file, keeping memory usage in mind:

```ini
net.netfilter.nf_conntrack_max = 524288
```

For TCP, timeouts for half-open states can be shortened so abandoned handshakes leave the table sooner. Change these only if you understand the effect on slow clients:

```ini
net.netfilter.nf_conntrack_tcp_timeout_syn_recv = 30
net.netfilter.nf_conntrack_tcp_timeout_syn_sent = 60
```

Avoid tracking traffic that does not need state. In nftables, packets can be marked `notrack` in the `raw` priority, or dropped before connection tracking in an earlier hook, which is shown in the baseline below.

## 4. nftables baseline ruleset

This baseline is intentionally conservative: it drops invalid packets and obvious garbage early, rate-limits new SSH connections, and leaves service ports open. Adapt the port list to your services.

Save as `/etc/nftables.conf`:

```nft
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
    # Addresses that must never appear as a source on a public interface.
    set bogon_v4 {
        type ipv4_addr
        flags interval
        elements = {
            0.0.0.0/8,
            10.0.0.0/8,
            100.64.0.0/10,
            127.0.0.0/8,
            169.254.0.0/16,
            172.16.0.0/12,
            192.0.0.0/24,
            192.168.0.0/16,
            198.18.0.0/15,
            224.0.0.0/4,
            240.0.0.0/4
        }
    }

    # Sources you decide to block during or after an incident.
    set blocklist_v4 {
        type ipv4_addr
        flags timeout
    }

    # Early drop before connection tracking.
    chain prerouting_raw {
        type filter hook prerouting priority raw; policy accept;

        # Malformed or out-of-state packets
        ct state invalid drop

        # Bogon sources on public interfaces. Remove private ranges here
        # if the server legitimately receives traffic from them
        # (private networks, VPN tunnels, cloud internal networks).
        iifname != "lo" ip saddr @bogon_v4 drop

        ip saddr @blocklist_v4 drop
    }

    chain input {
        type filter hook input priority filter; policy drop;

        iifname "lo" accept
        ct state established,related accept

        # ICMP: allow essential types, rate-limit echo requests
        ip protocol icmp icmp type { destination-unreachable, time-exceeded, parameter-problem } accept
        ip protocol icmp icmp type echo-request limit rate 20/second burst 40 packets accept
        ip6 nexthdr ipv6-icmp icmpv6 type { destination-unreachable, packet-too-big, time-exceeded, parameter-problem, nd-neighbor-solicit, nd-neighbor-advert, nd-router-advert } accept
        ip6 nexthdr ipv6-icmp icmpv6 type echo-request limit rate 20/second burst 40 packets accept

        # SSH: limit new connections per source address
        tcp dport 22 ct state new meter ssh_meter { ip saddr limit rate over 10/minute burst 20 packets } drop
        tcp dport 22 ct state new accept

        # Public web services (adjust to your deployment)
        tcp dport { 80, 443 } ct state new limit rate 5000/second burst 10000 packets accept
        tcp dport { 80, 443 } ct state new drop
        tcp dport { 80, 443 } accept

        counter drop
    }

    chain forward {
        type filter hook forward priority filter; policy drop;
    }

    chain output {
        type filter hook output priority filter; policy accept;
    }
}
```

Validate, apply, and make it persistent:

```bash
sudo nft -c -f /etc/nftables.conf     # syntax check only
sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
```

Important cautions:

- The private ranges in `bogon_v4` must be removed if the host receives legitimate traffic from them, for example on a private network or through a tunnel.
- The global limit on new web connections is a coarse safety valve. Set it well above your measured peak, otherwise it will throttle real users during normal traffic spikes.
- Per-source meters can be bypassed by botnets with many source addresses. They slow down single-source abuse; they do not stop distributed floods.
- Keep a second SSH session open while testing, and use the provider console if you lose access.

Block or unblock a source temporarily:

```bash
sudo nft add element inet filter blocklist_v4 '{ 198.51.100.23 timeout 1h }'
sudo nft delete element inet filter blocklist_v4 '{ 198.51.100.23 }'
```

## 5. Rate-limiting UDP and ICMP

Most servers do not need to answer unsolicited UDP on public ports. Drop UDP except for services you actually run, such as DNS, a VPN, QUIC/HTTP/3 or game traffic.

Add inside the `input` chain, before the final drop:

```nft
        # Example: a public DNS resolver or authoritative server
        udp dport 53 limit rate 2000/second burst 4000 packets accept

        # Example: WireGuard
        udp dport 51820 accept

        # Example: QUIC / HTTP/3
        udp dport 443 accept
```

If you do not serve DNS, make sure no resolver is listening on a public address, so the server cannot be abused as a reflector:

```bash
sudo ss -lnup | grep ':53 '
```

ICMP is useful for path MTU discovery and diagnostics, so rate-limit it rather than blocking it completely. The baseline above already does this.

Identify the protocols and sources of incoming traffic during an incident:

```bash
# Short capture for analysis; writes to a file, does not change traffic
sudo tcpdump -ni eth0 -c 10000 -w /tmp/incident-$(date +%F-%H%M).pcap

# Top destination ports and source addresses in the capture
sudo tcpdump -nr /tmp/incident-*.pcap | head -n 50
```

For high packet rates, `tcpdump` itself can drop packets; use short captures and rely on flow data (NetFlow, sFlow, IPFIX) from the provider or router where possible.

## 6. Early drops with XDP/eBPF

XDP runs a small program at the earliest point in the receive path, before the kernel allocates socket buffers. That makes it efficient for dropping unwanted packets at high rates.

Typical uses:

- Drop traffic to unused UDP ports.
- Drop known attack signatures, such as packets from amplification source ports that you never query.
- Maintain a blocklist in an eBPF map that can be updated without reloading firewall rules.

Starting points:

- [xdp-project/xdp-tutorial](https://github.com/xdp-project/xdp-tutorial) for writing and loading programs.
- Kernel documentation on XDP and eBPF in the Linux source tree (`Documentation/bpf`).

XDP still runs on the host, so it does not solve a saturated uplink. It raises the packet rate a host can discard, which helps against floods that fit within the link.

## 7. Layer 7: reverse proxy, WAF and abuse controls

Application-layer attacks use valid connections and requests, so they are handled where requests are understood.

### Reverse proxy

- Terminate connections at a reverse proxy (for example HAProxy or Nginx) and set timeouts that close slow clients.
- Limit concurrent connections and request rates per client address.
- Cache responses that do not depend on the user, so repeated requests do not reach the application.
- Keep expensive endpoints (search, login, report generation) behind stricter limits.

HAProxy example using stick tables:

```haproxy
frontend public
    bind :443 ssl crt /etc/haproxy/certs/example.pem
    stick-table type ip size 200k expire 30s store http_req_rate(10s),conn_cur
    http-request track-sc0 src
    # Deny clients sending requests too quickly (tune to your traffic)
    http-request deny deny_status 429 if { sc_http_req_rate(0) gt 100 }
    # Limit concurrent connections per client
    http-request deny deny_status 429 if { sc_conn_cur(0) gt 50 }
    timeout http-request 10s
    timeout client 30s
    default_backend app
```

The numeric limits are placeholders. Measure normal client behaviour first, including users behind carrier-grade NAT or corporate proxies who share one address.

### Web application firewall

[Coraza](https://github.com/corazawaf/coraza) with the OWASP Core Rule Set can block common malicious patterns. Start in detection-only mode, review false positives, then switch to blocking.

### Automated abuse blocking

- [Fail2ban](https://github.com/fail2ban/fail2ban) bans addresses that repeatedly fail authentication or trigger specific log patterns.
- [CrowdSec](https://github.com/crowdsecurity/crowdsec) detects abusive behaviour from logs and enforces decisions through bouncers at the firewall or reverse proxy.

These tools help against credential stuffing and noisy scanners. They are not volumetric DDoS mitigation.

### Hide the origin where appropriate

If a website is served through a reverse proxy, CDN or L7 protection service, restrict the origin server so it only accepts traffic from that front layer. Otherwise attackers can bypass the protection by connecting to the origin address directly.

## 8. Detection and alerting

- Monitor pps, bandwidth, connection counts and error rates, and alert on deviations from baseline.
- [FastNetMon](https://github.com/pavel-odintsov/fastnetmon) analyses flow telemetry (sFlow, NetFlow, IPFIX) or mirrored traffic and can trigger notifications or BGP actions when thresholds are crossed.
- Log firewall drops with counters (`counter` in nftables) so you can see which rule is absorbing traffic:

```bash
sudo nft list chain inet filter input
watch -n 2 'sudo nft list chain inet filter prerouting_raw'
```

- Check socket and connection states:

```bash
ss -s
ss -nt state syn-recv | wc -l
```

## 9. Network-level options: RTBH and FlowSpec

If you operate your own network (your own ASN and routers running [BIRD](https://bird.network.cz/) or [FRRouting](https://frrouting.org/)), two BGP mechanisms are commonly used with upstream providers:

- **Remotely Triggered Black Hole (RTBH).** Announce the attacked prefix with a blackhole community so upstream networks drop traffic to it. This protects the rest of your network, but the attacked address becomes unreachable. It is a last resort.
- **BGP FlowSpec.** Distribute match-and-action rules (for example, drop UDP from a given source port towards a destination) to cooperating routers, so only matching traffic is discarded.

Both require prior agreement with your upstream or IXP route servers and careful filtering, because a mistake can blackhole legitimate traffic. Coordinate and test them before an incident.

## 10. Incident checklist

1. **Confirm it is an attack.** Compare current pps, bandwidth, connections and errors with the baseline. Rule out a traffic spike from a launch, crawler or backup job.
2. **Identify the type.** Volumetric UDP/ICMP, SYN flood, reflection, or HTTP flood? Use interface counters, captures and proxy logs.
3. **Check the link.** If the uplink is saturated, contact the hosting provider or mitigation service immediately and provide target IPs, start time and observed traffic type.
4. **Apply host controls within capacity.** Confirm nftables rules are loaded, enable stricter rate limits if appropriate, and block clearly abusive sources.
5. **Protect the application.** Enable stricter proxy limits, caching and WAF rules for targeted endpoints.
6. **Preserve evidence.** Save captures, logs, graphs and timestamps.
7. **Communicate.** Inform internal stakeholders and, if relevant, customers through a status page.
8. **Avoid collateral damage.** Do not block large shared networks or countries without understanding the impact on legitimate users.

## 11. After the incident

- Record a timeline: detection, escalation, mitigation start, recovery.
- Review which controls helped and which caused problems for legitimate traffic.
- Adjust thresholds, limits and monitoring based on what was observed.
- Review the provider's mitigation behaviour and whether the protection tier matched the attack.
- Update this runbook and the contact list.

---

Back to the [handbook README](../README.md).
