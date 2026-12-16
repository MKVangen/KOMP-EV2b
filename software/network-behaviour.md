# Network behaviour

Test dates: 15–16 December 2026. Device software 4.3.2. Tests were performed on an authorised local network with the device connected over Wi-Fi. Device identifiers and private network details are omitted.

## Method

A Linux workstation on the local network was used for ARP, ICMP and TCP connect tests. DHCP and ARP tables and connection tracking were read from the existing router. No router configuration changes, traffic redirection or traffic payload capture were performed.

The device address was correlated with the MAC shown by the family app and router. Active ARP replies further confirmed the local address. The same address and MAC were observed after the [factory reset](factory-reset.md).

The commands below use placeholders. Replace them with the address of an authorised test device and the appropriate local interface.

```sh
sudo arping -I INTERFACE -c 3 -w 5 DEVICE_IP
ping -c 3 -W 2 DEVICE_IP
ip neigh show DEVICE_IP
```

TCP connect tests used Nmap 7.98 in a container with host networking. The actual image was `docker.io/instrumentisto/nmap:latest`; that tag is mutable, so verify the Nmap version when reproducing the test.

```sh
timeout 150s podman run --rm -it --network=host \
  docker.io/instrumentisto/nmap:latest \
  -sT -Pn -n --top-ports 100 --max-retries 1 \
  --host-timeout 120s --stats-every 10s --reason -v DEVICE_IP
```

The pre-reset extended test used the same options with `--top-ports 1000`, `--host-timeout 300s` and an outer timeout of 330 seconds. An earlier scan was stopped after approximately 43 minutes without usable results and is excluded from comparisons.

## Local results

| Test | Before reset | After reset |
| --- | --- | --- |
| DHCP address and MAC | Confirmed | Unchanged |
| Active ARP | 3/3 replies | 3/3 replies |
| ICMP echo | 0/3 replies | 0/3 replies |
| TCP top 100 | 100 filtered, no-response | 100 filtered, no-response |
| Total top-100 scan time | 21.04 s | 21.04 s |
| TCP top 1000 | 1000 filtered, no-response (201.26 s) | Not repeated |

No open or closed TCP ports were reported in the completed scans. The Nmap status indicating that the host is up was user-set by `-Pn`, not an independent host response.

These results do not establish that local services are absent, that filtering occurs on the device rather than elsewhere on the network, or that all TCP ports behave identically. No UDP port scan was performed.

## Outbound connections

Router connection-tracking snapshots were collected before and after reset. Entries in `/proc/net/nf_conntrack` and `/proc/net/ip_conntrack` represented the same connections and were not counted twice. The table uses stable destination labels in place of the observed public server addresses.

| Connection | Before reset | After reset |
| --- | ---: | ---: |
| Destination A, TCP/443 established | 5 | 7 |
| Destination B, TCP/443 established | 5 | 7 |
| Destination C, TCP/443 established | 6 | 7 |
| Destination D, TCP/443 established | 1 | 1 |
| TCP/80 TIME_WAIT (combined) | 2 | 2 |
| UDP/53 to router | 5 | 5 |

The same four external destination addresses were observed in both snapshots. Reverse DNS returned Amazon EC2 hostnames in `eu-central-1` for each address. Separate forward lookups of five previously identified service-domain candidates yielded three IPv4 results, none directly matching the four observed destinations. Actual device DNS requests were not captured; service-to-address mapping remains unverified.

Connection tracking establishes transport-level observations only. It does not identify HTTP content, TLS sessions or specific application operations. Counts are snapshots, not a controlled measurement of a reset-induced change.

## Result

The tested local accessibility was unchanged after factory reset. Normal cloud-connected functionality was restored; no local shell was identified. The extended TCP scan was deliberately not repeated after reset.
