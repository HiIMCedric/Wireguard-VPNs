# Multi-Site Hub-and-Spoke WireGuard VPN in Containerlab

Two branch offices connect to a headquarters gateway (`hq-gw`) over an untrusted
transit router (`isp`). The hub uses a single `wg0` interface with two peers.
Branch-to-branch traffic goes through the hub.

## Topology

```
 hq-server --- hq-gw ---------+
                              |
 host-east --- branch-east --- isp
                              |
 host-west --- branch-west ---+
```

| Node        | LAN (eth1)       | WAN                    | Tunnel (wg0)  |
|-------------|------------------|------------------------|---------------|
| hq-gw       | 10.10.0.1/24     | eth2 192.0.2.2/24      | 172.31.0.1/24 |
| branch-east | 10.20.0.1/24     | eth2 198.51.100.2/24   | 172.31.0.2/24 |
| branch-west | 10.30.0.1/24     | eth2 203.0.113.2/24    | 172.31.0.3/24 |
| isp         | -                | eth1 192.0.2.1/24, eth2 198.51.100.1/24, eth3 203.0.113.1/24 | - |
| hq-server   | 10.10.0.100/24   | -                      | -             |
| host-east   | 10.20.0.10/24    | -                      | -             |
| host-west   | 10.30.0.10/24    | -                      | -             |

All three WireGuard gateways listen on UDP 51820.

### Cryptokey routing (AllowedIPs)

| Configured on | Peer        | AllowedIPs                                 |
|---------------|-------------|--------------------------------------------|
| hq-gw         | branch-east | 172.31.0.2/32, 10.20.0.0/24                |
| hq-gw         | branch-west | 172.31.0.3/32, 10.30.0.0/24                |
| branch-east   | hq-gw       | 172.31.0.0/24, 10.10.0.0/24, 10.30.0.0/24  |
| branch-west   | hq-gw       | 172.31.0.0/24, 10.10.0.0/24, 10.20.0.0/24  |

AllowedIPs works in both directions. On send, it picks the peer for a
destination address. On receive, it drops a decrypted packet whose source address
is not listed for the peer that sent it. `wg set` does not add kernel routes, so
the topology adds them explicitly.

## Repository layout

```
README.md
lab.clab.yml
keys/          # generated at deploy time; only .gitkeep is committed
```

`.gitignore` keeps generated keys and Containerlab runtime files out of Git.

## Prerequisites

- Docker and Containerlab
- The WireGuard kernel module on the host: `sudo modprobe wireguard`
- Internet access from the containers (each node installs packages with `apk`)

## Deploy

```bash
mkdir -p keys          # must be a directory, not a file
sudo modprobe wireguard
sudo containerlab deploy -t lab.clab.yml --reconfigure
```

Wait about 10 seconds before testing so both spokes can complete a handshake.

To rotate keys:

```bash
sudo rm -f keys/*.key keys/*.pub
sudo containerlab deploy -t lab.clab.yml --reconfigure
```

To remove the lab:

```bash
sudo containerlab destroy -t lab.clab.yml --cleanup
```

## Validation

### Test 1: Multi-peer hub handshake

```bash
docker exec -it clab-wg-hub-spoke-hq-gw wg show
```

Expected: `wg0` listening on 51820 with two peers, `198.51.100.2:51820` and
`203.0.113.2:51820`, each with the AllowedIPs above, a latest handshake and
non-zero received bytes.

### Test 2: Spoke-to-hub HTTP access

```bash
docker exec -it clab-wg-hub-spoke-host-east curl -i -s http://10.10.0.100:8080/status.json
```

Expected: `HTTP/1.0 200 OK` and `{"hub":"hq-server","vpn":"operational"}`.

### Test 3: Inter-branch routing

```bash
docker exec -it clab-wg-hub-spoke-host-east ping -c 4 10.30.0.10
```

Expected: 4 packets transmitted, 4 received, 0% packet loss. For the reverse
direction, ping `10.20.0.10` from `clab-wg-hub-spoke-host-west`.

### Test 4: Overlay hops

```bash
docker exec -it clab-wg-hub-spoke-host-west traceroute -n -w 1 10.10.0.100
```

Expected: `10.30.0.1`, `172.31.0.1`, `10.10.0.100`. No ISP addresses.

### Test 5: Cryptokey routing isolation

```bash
docker exec -it clab-wg-hub-spoke-host-west sh -c "ip addr add 10.99.0.10/24 dev eth1 && ping -c 2 -W 1 -I 10.99.0.10 10.10.0.100"
```

Expected: 2 packets transmitted, 0 received, 100% packet loss.

**Showing that AllowedIPs caused the drop.** Packet loss alone does not prove it:
`hq-gw` has no tunnel route back to `10.99.0.0/24`, so the ping would fail even if
the request were accepted. Run these captures in two other terminals, then repeat
the ping:

```bash
# Spoofed requests SHOULD appear here: they enter the tunnel
docker exec -it clab-wg-hub-spoke-branch-west tcpdump -ni wg0 src host 10.99.0.10

# Nothing should appear here: WireGuard on the hub discards them
docker exec -it clab-wg-hub-spoke-hq-gw tcpdump -ni wg0 src host 10.99.0.10
```

To repeat the test, remove the extra address first (otherwise `ip addr add` fails
and the ping never runs):

```bash
docker exec clab-wg-hub-spoke-host-west ip addr del 10.99.0.10/24 dev eth1
```

## Testing log

Deployed with Containerlab in GitHub Codespaces on 2026-11-27.

| Test | Check                                  | Result |
|------|----------------------------------------|--------|
| 1    | Two peers with handshakes on `hq-gw`   | Pass   |
| 2    | HTTP access from `host-east`           | Pass   |
| 3    | Ping from `host-east` to `host-west`   | Pass   |
| 4    | Traceroute through `172.31.0.1`        | Pass   |
| 5    | Spoofed source is dropped              | Pass   |

### Test 1 output

```text
$ docker exec -it clab-wg-hub-spoke-hq-gw wg show
interface: wg0
  public key: 5g6hrW97W6hfdIjEcEyy4uG65IH2MNEQCJEgv4QCC00=
  private key: (hidden)
  listening port: 51820

peer: 8cbW2qt5J3PhzRjOnxWMDxKd831eLJpzHFv8FvoQ2wA=
  endpoint: 203.0.113.2:51820
  allowed ips: 172.31.0.3/32, 10.30.0.0/24
  latest handshake: 22 seconds ago
  transfer: 180 B received, 92 B sent

peer: KdGDqmqOuOMnqCuhppHa6YXpDeLVA7UcfPcs3MVkwnI=
  endpoint: 198.51.100.2:51820
  allowed ips: 172.31.0.2/32, 10.20.0.0/24
  latest handshake: 22 seconds ago
  transfer: 180 B received, 92 B sent
```

### Test 2 output

```text
$ docker exec -it clab-wg-hub-spoke-host-east curl -i -s http://10.10.0.100:8080/status.json
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.10
Date: Fri, 27 Nov 2026 07:00:23 GMT
Content-type: application/json
Content-Length: 40
Last-Modified: Fri, 27 Nov 2026 06:57:04 GMT

{"hub":"hq-server","vpn":"operational"}
```

### Test 3 output

```text
$ docker exec -it clab-wg-hub-spoke-host-east ping -c 4 10.30.0.10
PING 10.30.0.10 (10.30.0.10): 56 data bytes
64 bytes from 10.30.0.10: seq=0 ttl=61 time=0.329 ms
64 bytes from 10.30.0.10: seq=1 ttl=61 time=0.343 ms
64 bytes from 10.30.0.10: seq=2 ttl=61 time=0.311 ms
64 bytes from 10.30.0.10: seq=3 ttl=61 time=0.320 ms

--- 10.30.0.10 ping statistics ---
4 packets transmitted, 4 packets received, 0% packet loss
round-trip min/avg/max = 0.311/0.325/0.343 ms
```

### Test 4 output

```text
$ docker exec -it clab-wg-hub-spoke-host-west traceroute -n -w 1 10.10.0.100
traceroute to 10.10.0.100 (10.10.0.100), 30 hops max, 46 byte packets
 1  10.30.0.1  0.009 ms  0.006 ms  0.027 ms
 2  172.31.0.1  0.130 ms  0.131 ms  0.184 ms
 3  10.10.0.100  0.165 ms  0.116 ms  0.042 ms
```

### Test 5 output

```text
$ docker exec -it clab-wg-hub-spoke-host-west sh -c "ip addr add 10.99.0.10/24 dev eth1 && ping -c 2 -W 1 -I 10.99.0.10 10.10.0.100"
PING 10.10.0.100 (10.10.0.100) from 10.99.0.10: 56 data bytes

--- 10.10.0.100 ping statistics ---
2 packets transmitted, 0 packets received, 100% packet loss
```

## Design notes

| Choice | Reason |
|--------|--------|
| Peers are added by a background loop | `exec` runs inside Containerlab's node workers, and the default worker count equals the host CPU count. Blocking waits on other nodes' keys can occupy every worker and stall the deploy. |
| Public keys are re-derived on every run | A `.pub` file cannot drift from its `.key` file. Files are moved into place so peers never read a partial key. |
| `ip route replace default` | The management interface `eth0` already provides a default route, so `ip route add default` fails. |
| `listen-port 51820` on the spokes | Without it each spoke uses a random source port, which does not match the expected Test 1 output. |
| `persistent-keepalive 25` on the spokes | Starts the handshake without waiting for user traffic. The hub learns each spoke's endpoint from it. |
| ICMP redirects disabled on `hq-gw` | Traffic between branches enters and leaves on `wg0`, which triggers redirects. They share a rate limit with traceroute replies. |
| `rp_filter=0` on `branch-west` | With strict reverse-path filtering, the branch drops the spoofed packet itself and Test 5 passes without exercising WireGuard. |
| Rewritten `status.json` command | The skeleton's quoting strips the double quotes and writes `{hub:hq-server,vpn:operational}`. |

## Troubleshooting

Check `wg show` on both ends before looking at routing.

| Symptom | Check |
|---------|-------|
| A peer is missing from `wg show` | `cat /tmp/peer-*.log` on that node, and confirm the peer's `.pub` file exists in `keys/` |
| No handshake, `0 B received` | Compare `wg show wg0 public-key` on a node with its `/tmp/keys/<node>.pub`. If they differ, rotate keys. |
| `Unknown device type` at deploy | Load the kernel module on the host |
| Bind mount error for `/tmp/keys` | Remove any regular file named `keys`, then `mkdir keys` |
| HTTP request refused | `cat /tmp/http.log` on `hq-server` |

## Security note

For lab convenience, all three gateways mount the same `keys/` directory, so each
can read the others' private keys. In production, each site should hold only its
own private key and exchange public keys.
