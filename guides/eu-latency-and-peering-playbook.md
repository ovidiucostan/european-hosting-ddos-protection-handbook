# EU Latency and Peering Playbook

How to choose between European datacenter regions and prove the choice with repeatable measurements. The playbook covers regional trade-offs, peering checks, and a test routine built on `ping`, `mtr`, `iperf3` and Smokeping.

It does not publish latency figures. Results depend on where you measure from, which networks your users are on, and the time of day, so the only numbers that matter are the ones you collect from your own vantage points.

## Contents

- [1. Think in user networks, not just cities](#1-think-in-user-networks-not-just-cities)
- [2. Regional profiles](#2-regional-profiles)
- [3. Plan the measurement](#3-plan-the-measurement)
- [4. Ping and mtr](#4-ping-and-mtr)
- [5. Throughput with iperf3](#5-throughput-with-iperf3)
- [6. Trends over time with Smokeping](#6-trends-over-time-with-smokeping)
- [7. Measure from your users' networks with RIPE Atlas](#7-measure-from-your-users-networks-with-ripe-atlas)
- [8. BGP and PeeringDB checks](#8-bgp-and-peeringdb-checks)
- [9. Run a multi-location latency sweep](#9-run-a-multi-location-latency-sweep)
- [10. Decision worksheet](#10-decision-worksheet)

## 1. Think in user networks, not just cities

Geographic distance sets a lower bound on latency, but the route decides how close you get to it. Two effects matter most:

- **Peering vs transit.** If the hosting network exchanges traffic directly with your users' access networks, at an Internet exchange or through private peering, the path is usually short. If traffic goes through one or more transit providers, it may travel to another city and back.
- **Interconnection hubs.** Frankfurt, Amsterdam, London and Paris host large exchanges where many networks meet. A provider well connected there can serve users in other countries efficiently, even if the server is not in the users' country.

So compare providers by measured paths from the networks your users actually use, not by the city name alone.

## 2. Regional profiles

These are qualitative starting points for building a shortlist. Verify each one with measurements.

| Region | Example locations | Often a good fit for | What to check |
| --- | --- | --- | --- |
| Western European hubs | Frankfurt, Amsterdam | Users spread across Europe; services that depend on many peerings and cloud interconnections | Peering with your users' ISPs; congestion at peak hours on popular routes |
| Central Europe | Vienna, Warsaw | Users in Germany, Austria, Poland, Czechia, Slovakia, Hungary and neighbouring countries | Whether traffic to local ISPs stays regional or detours through a western hub |
| Eastern and South-Eastern Europe | Bucharest, Sofia | Users in Romania, Bulgaria, the Balkans, and nearby Black Sea markets | Local IXP presence and upstream diversity |
| Western and Southern Europe | Paris, Marseille, Madrid, Milan | Users in France, Spain, Portugal, Italy, and connections towards North Africa and the Middle East, where Marseille is a major cable landing area | Routes to southern European ISPs; onward connectivity if you serve other continents |
| North-Western Europe | Dublin | Users in Ireland and the UK, and transatlantic paths | Routes to UK and US networks |
| Eastern United States | Ashburn | Users in North America who still need a provider with European operations | Transatlantic latency; data residency requirements if EU user data is stored there |

If your users are concentrated in one country, start with locations in or near that country and one major hub, then let the measurements decide. If they are spread across Europe, a well-peered hub is often a reasonable baseline to beat.

For services with EU data residency requirements, also confirm where data is stored and processed, including backups.

## 3. Plan the measurement

A useful comparison is repeatable. Define these before running anything:

- **Vantage points.** At least one host in each region where you have many users. A laptop on home Wi-Fi is fine for a first look, but wired connections and servers give more stable results.
- **Targets.** One stable test IP or looking glass per candidate location and provider. Only test targets that the provider publishes for this purpose.
- **Time windows.** Include a weekday working period and the evening peak, and ideally repeat over several days.
- **Metrics.** Median and percentile latency, jitter, packet loss, and throughput. Interactive applications care about latency and jitter; bulk transfers care about throughput; voice, video and games care about loss and jitter.
- **Records.** Save raw output with timestamps so results can be compared later.

Install the tools on Debian or Ubuntu:

```bash
sudo apt update
sudo apt install -y iputils-ping mtr-tiny iperf3 traceroute whois jq
```

On AlmaLinux or Rocky Linux:

```bash
sudo dnf install -y iputils mtr iperf3 traceroute whois jq
```

## 4. Ping and mtr

### Ping baseline

```bash
ping -c 100 -i 0.2 203.0.113.10
```

The summary reports packet loss and `min/avg/max/mdev`. `mdev` is the mean deviation, a simple jitter indicator.

To check behaviour with larger packets, send probes close to the path MTU without fragmentation:

```bash
ping -c 50 -s 1400 -M do 203.0.113.10
```

### mtr: where the path changes

`mtr` combines traceroute and ping. It shows every hop, so you can see where latency increases or where loss begins.

```bash
# Report mode, 100 cycles, with AS numbers per hop
sudo mtr -rwzbc 100 203.0.113.10

# TCP probes to port 443, useful when ICMP is treated differently
sudo mtr -rwzbc 100 -T -P 443 203.0.113.10

# Save a timestamped report
sudo mtr -rwzbc 100 203.0.113.10 > "mtr-$(date +%F-%H%M).txt"
```

How to read the output:

- Loss on an intermediate hop that disappears on later hops is usually the router rate-limiting its own replies, not real loss. Loss that continues to the destination is what matters.
- A sudden latency jump between two hops can indicate a long link, congestion, or a route through another city. The AS numbers help identify which networks are involved.
- Compare the same target at different times. A route that is fine in the morning and worse in the evening suggests congestion.

## 5. Throughput with iperf3

`iperf3` measures TCP or UDP throughput between two hosts you control, for example a test server from the provider and your own machine. Do not run it against public test IPs that are only meant for ping.

On the server:

```bash
iperf3 -s
```

From the client:

```bash
# TCP, client uploads to the server
iperf3 -c SERVER_IP -t 30

# TCP, client downloads from the server
iperf3 -c SERVER_IP -t 30 -R

# TCP with parallel streams, to see whether a single stream is limited
iperf3 -c SERVER_IP -t 30 -P 4

# UDP at a chosen target bitrate, reports loss and jitter
iperf3 -c SERVER_IP -u -b 100M -t 30
```

Run tests more than once and at different times. Throughput is limited by the slowest segment on the path, which may be your own connection rather than the provider's network.

## 6. Trends over time with Smokeping

One-off tests miss recurring congestion. Smokeping sends groups of probes at fixed intervals and graphs latency and loss over time.

```bash
sudo apt install -y smokeping
```

Add targets to `/etc/smokeping/config.d/Targets`:

```ini
+ europe
menu = European locations
title = European candidate locations

++ frankfurt_example
menu = Frankfurt example
title = Frankfurt candidate
host = 203.0.113.10

++ bucharest_example
menu = Bucharest example
title = Bucharest candidate
host = 203.0.113.20
```

Validate and restart:

```bash
sudo smokeping --check
sudo systemctl restart smokeping
```

Let it collect data for at least a few days. Look for locations that stay stable through evening peaks, and for loss that appears at the same time every day. Smokeping measures only from the host it runs on, so place monitors where your users are or repeat the test from several vantage points.

## 7. Measure from your users' networks with RIPE Atlas

[RIPE Atlas](https://www.ripe.net/analyse/internet-measurements/ripe-atlas/) runs probes in many networks and countries. It lets you measure towards a target from probes in the countries and networks your users are in, instead of only from your own location.

Typical workflow:

1. Create a RIPE Atlas account and check the credit balance.
2. Create a ping or traceroute measurement towards the candidate target, selecting probes by country or ASN.
3. Compare median latency and loss per country or network across candidate locations.

The Atlas command-line tools or API can automate this. Respect the platform's terms and credit limits.

## 8. BGP and PeeringDB checks

Before ordering, check how a provider's network is connected.

### Which network announces the target?

```bash
# Origin and route information from the RIPE database
whois -h whois.ripe.net 203.0.113.10 | grep -iE 'route|origin|descr|country'

# RIPEstat: prefix overview for an IP
curl -s "https://stat.ripe.net/data/prefix-overview/data.json?resource=203.0.113.10" \
  | jq '.data.resource, [.data.asns[] | {asn, holder}]'

# RIPEstat: neighbours of an ASN (left = upstream, right = downstream, uncertain = peer)
curl -s "https://stat.ripe.net/data/asn-neighbours/data.json?resource=AS64496" \
  | jq '[.data.neighbours[] | {asn, type}]'
```

`AS64496` is a documentation example; replace it with the ASN you are investigating.

### PeeringDB

[PeeringDB](https://www.peeringdb.com/) lists a network's IXP memberships, facilities, traffic profile and peering policy.

```bash
# Network record by ASN
curl -s "https://www.peeringdb.com/api/net?asn=AS64496" | jq '.data[] | {name, website, policy_general, info_scope}'
```

Questions to answer from PeeringDB, looking glasses and `mtr -z` output:

- Is the provider present at the IXPs where your users' access networks are present?
- Does the path from your vantage point cross the expected networks, or does it detour through another country?
- Does the provider publish a looking glass so you can see the return path from its network towards your users?
- Are there multiple upstreams, so a single transit problem does not isolate the location?

Looking glasses show the provider's view of routing. Use them together with measurements from your side, because the forward and return paths can differ.

## 9. Run a multi-location latency sweep

The script below measures a list of test targets from the machine you run it on and writes timestamped `ping` and `mtr` reports plus a CSV summary. Fill the target list with test IPs that each provider publishes or gives you on request (for NexonHost's 12 dedicated server locations, ask NexonHost sales or support), or with your own test servers. The example entries use reserved documentation addresses (RFC 5737) and must be replaced before running.

Save as `eu-latency-sweep.sh`. It uses ICMP `ping` and `mtr` when they work, and also records TCP `mtr` to port 443, which still works on networks that filter ICMP:

```bash
#!/usr/bin/env bash
# Measure latency and path to a list of provider test targets.
# Usage: ./eu-latency-sweep.sh [output-directory]
# Optional: COUNT=100 (probes per target), TCP_PORT=443
set -uo pipefail

OUT="${1:-latency-sweep-$(date +%F-%H%M)}"
COUNT="${COUNT:-60}"
TCP_PORT="${TCP_PORT:-443}"
mkdir -p "$OUT"

for tool in ping mtr; do
  command -v "$tool" >/dev/null 2>&1 || echo "warning: $tool not found; related columns will be n/a" >&2
done
if [ "$(id -u)" -ne 0 ] && ! sudo -n true 2>/dev/null; then
  echo "note: mtr may need root or passwordless sudo; otherwise mtr reports can be empty" >&2
fi

# location|test IP
TARGETS=(
  # Replace these RFC 5737 documentation addresses with real test IPs.
  "frankfurt|192.0.2.10"
  "amsterdam|198.51.100.10"
  "bucharest|203.0.113.10"
)

SUMMARY="$OUT/summary.csv"
echo "timestamp,location,ip,icmp_loss,icmp_min_ms,icmp_avg_ms,icmp_max_ms,icmp_mdev_ms,tcp_loss,tcp_avg_ms" > "$SUMMARY"

run_mtr() {
  # run_mtr <output-file> <target> [extra mtr options...]
  local out="$1"; shift
  if [ "$(id -u)" -eq 0 ]; then
    mtr -rwzbc "$COUNT" "$@" > "$out" 2>&1
  else
    sudo -n mtr -rwzbc "$COUNT" "$@" > "$out" 2>&1
  fi
}

for entry in "${TARGETS[@]}"; do
  loc="${entry%%|*}"
  ip="${entry##*|}"
  ts="$(date -Is)"
  echo "== $loc ($ip) at $ts"

  loss=n/a; min=n/a; avg=n/a; max=n/a; mdev=n/a
  if command -v ping >/dev/null 2>&1; then
    ping_out="$(ping -c "$COUNT" -i 0.2 -q "$ip" 2>&1 || true)"
    printf '%s\n' "$ping_out" > "$OUT/ping-$loc.txt"
    loss="$(printf '%s\n' "$ping_out" | sed -n 's/.*, \([0-9.]*%\) packet loss.*/\1/p')"
    rtt="$(printf '%s\n' "$ping_out" | sed -n 's/.*= \([0-9./]*\) ms.*/\1/p')"
    if [ -n "$rtt" ]; then
      IFS='/' read -r min avg max mdev <<< "$rtt"
    fi
  fi

  tcp_loss=n/a; tcp_avg=n/a
  if command -v mtr >/dev/null 2>&1; then
    run_mtr "$OUT/mtr-icmp-$loc.txt" "$ip" || true
    run_mtr "$OUT/mtr-tcp-$loc.txt" "$ip" -T -P "$TCP_PORT" || true
    # Works with or without the AS column added by -z
    l="$(awk 'END {for (i = 1; i <= NF; i++) if ($i ~ /%$/) {print $i; exit}}' "$OUT/mtr-tcp-$loc.txt" 2>/dev/null)"
    a="$(awk 'END {for (i = 1; i <= NF; i++) if ($i ~ /%$/) {print $(i + 3); exit}}' "$OUT/mtr-tcp-$loc.txt" 2>/dev/null)"
    case "$l" in *%) tcp_loss="$l" ;; esac
    case "$a" in ''|*[!0-9.]*) ;; *) tcp_avg="$a" ;; esac
  fi

  echo "$ts,$loc,$ip,${loss:-n/a},${min:-n/a},${avg:-n/a},${max:-n/a},${mdev:-n/a},$tcp_loss,$tcp_avg" >> "$SUMMARY"
done

echo
echo "Summary written to $SUMMARY"
if command -v column >/dev/null 2>&1; then
  column -s, -t "$SUMMARY"
else
  cat "$SUMMARY"
fi
```

Run it:

```bash
chmod +x eu-latency-sweep.sh
./eu-latency-sweep.sh

# Longer sample
COUNT=200 ./eu-latency-sweep.sh sweep-long
```

Then:

- Run it from each vantage point and at each time window, keeping the output directories.
- Open the `mtr` reports to see which networks carry traffic to each location.
- Compare locations by stability across runs, not by the single best result.
- Treat unreachable targets with caution: ICMP may be filtered somewhere on the path, so compare the ICMP and TCP columns before concluding there is an outage.
- Very low TCP times can indicate a local proxy or middlebox answering the TCP handshake instead of the target. If TCP results look unrealistically low compared with ICMP, measure from another network.

## 10. Decision worksheet

Fill in one row per candidate location and vantage point.

| Candidate | Vantage point | Time window | Median latency | Jitter | Loss | Throughput | Path notes (ASes, detours) | DDoS protection fit | Cost and terms |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | |
| | | | | | | | | | |

Choose the location that performs consistently for your main user networks, meets your DDoS protection and data residency requirements, and fits your budget. If two locations are close, prefer the one with more stable evening-peak results and better upstream diversity.

---

Back to the [handbook README](../README.md).
