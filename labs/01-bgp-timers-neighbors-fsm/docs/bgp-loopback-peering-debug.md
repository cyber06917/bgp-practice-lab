# BGP Loopback Peering — Debug Log Notes

**Topology:** R1 (`1.1.1.1`, AS `65001`) ↔ R2 (`2.2.2.2`, AS `65002`)  
**Debug Command:** `debug ip bgp` (disable with `undebug all` or `u all`)

---

## 1. Phase 1: R2 Before Loopback & `update-source` Were Ready (`18:54` – `18:56`)

R2 had three neighbor entries configured (`1.1.1.1`, `172.16.0.1`, and `10.1.0.1`), all failing for two different reasons:

### A. Loopback Peer (`1.1.1.1`) — Missing `update-source` Interface
```text
*Dec 29 18:54:34.406: BGP: 1.1.1.1 Active open failed - update-source NULL is not available, open active delayed 9216ms (35000ms max, 60% jitter)
```
* `update-source NULL is not available` means the interface referenced in `neighbor 1.1.1.1 update-source ...` did not exist yet, was down, or had no IP assigned on R2.
* BGP never even transitioned to `Active` or sent a TCP packet—it simply delayed and retried every ~7–14 seconds.

### B. Old Physical-Link Peers (`172.16.0.1` & `10.1.0.1`) — Connection Refused
```text
*Dec 29 18:54:31.324: BGP: 172.16.0.1 active went from Idle to Active
*Dec 29 18:54:31.325: BGP: 172.16.0.1 open active, local address 172.16.0.2
*Dec 29 18:54:31.333: BGP: 172.16.0.1 open failed: Connection refused by remote host
*Dec 29 18:54:31.333: BGP: 172.16.0.1 Active open failed - tcb is not available, open active delayed 11264ms (35000ms max, 60% jitter)
*Dec 29 18:54:31.333: BGP: ses global 172.16.0.1 (0x1147B308:0) act Reset (Active open failed).
*Dec 29 18:54:31.337: BGP: 172.16.0.1 active went from Active to Idle
*Dec 29 18:54:31.337: BGP: nbr global 172.16.0.1 Active open failed - open timer running
```
```text
*Dec 29 18:54:39.540: BGP: 10.1.0.1 active went from Idle to Active
*Dec 29 18:54:39.541: BGP: 10.1.0.1 open active, local address 10.1.0.2
*Dec 29 18:54:39.548: BGP: 10.1.0.1 open failed: Connection refused by remote host
*Dec 29 18:54:39.548: BGP: 10.1.0.1 Active open failed - tcb is not available, open active delayed 11264ms (35000ms max, 60% jitter)
*Dec 29 18:54:39.548: BGP: ses global 10.1.0.1 (0x1147A3F8:0) act Reset (Active open failed).
*Dec 29 18:54:39.552: BGP: 10.1.0.1 active went from Active to Idle
*Dec 29 18:54:39.553: BGP: nbr global 10.1.0.1 Active open failed - open timer running
```
* R2 actively initiated TCP port 179 to R1's physical IPs (`172.16.0.1` and `10.1.0.1`), and R1 replied with a TCP Reset (`Connection refused by remote host`) because R1 was not listening for BGP on those physical addresses.

---

## 2. Phase 2: R1 Waiting for R2 (`18:57:19` – `18:58:30`)

Once R1 had `Loopback1` (`1.1.1.1/32`) and `update-source Loopback1` configured, R1 actively tried to reach R2 (`2.2.2.2`) while R2 was still not listening on TCP port 179:

```text
*Dec 29 18:57:19.942: BGP: 2.2.2.2 active went from Idle to Active
*Dec 29 18:57:19.942: BGP: 2.2.2.2 open active, local address 1.1.1.1
*Dec 29 18:57:19.949: BGP: 2.2.2.2 open failed: Connection refused by remote host
*Dec 29 18:57:19.950: BGP: 2.2.2.2 Active open failed - tcb is not available, open active delayed 12288ms (35000ms max, 60% jitter)
*Dec 29 18:57:19.950: BGP: ses global 2.2.2.2 (0x1007D0C0:0) act Reset (Active open failed).
*Dec 29 18:57:19.953: BGP: 2.2.2.2 active went from Active to Idle
*Dec 29 18:57:19.954: BGP: nbr global 2.2.2.2 Active open failed - open timer running
```
* `local address 1.1.1.1` confirms `update-source Loopback1` is working properly.
* R1 looped between `Idle` and `Active` with randomized backoff timers (up to 35s max with 60% jitter).

---

## 3. Phase 3: Successful Loopback eBGP Peering (`18:58:38`)

When R2 initiated the TCP connection to `1.1.1.1`, R1 switched to **`passive`** mode and completed the FSM transition to `Established`:

### Idle → Connect
```text
*Dec 29 18:58:38.167: BGP: 2.2.2.2 passive open to 1.1.1.1
*Dec 29 18:58:38.167: BGP: Fetched peer 2.2.2.2 from tcb
*Dec 29 18:58:38.167: BGP: 2.2.2.2 passive went from Idle to Connect
*Dec 29 18:58:38.168: BGP: ses global 2.2.2.2 (0x10D379D8:0) pas Setting open delay timer to 60 seconds.
```

### Receive `OPEN` from R2 (AS `65002`)
```text
*Dec 29 18:58:38.171: BGP: 2.2.2.2 passive rcv message type 1, length (excl. header) 38
*Dec 29 18:58:38.171: BGP: ses global 2.2.2.2 (0x10D379D8:0) pas Receive OPEN
*Dec 29 18:58:38.172: BGP: 2.2.2.2 passive rcv OPEN, version 4, holdtime 180 seconds
*Dec 29 18:58:38.172: BGP: 2.2.2.2 passive rcvd OPEN w/ optional parameter type 2 (Capability) len 6
*Dec 29 18:58:38.173: BGP: 2.2.2.2 passive OPEN has MP_EXT CAP for afi/safi: 1/1
*Dec 29 18:58:38.173: BGP: 2.2.2.2 passive OPEN has ROUTE-REFRESH capability(old) for all address-families
*Dec 29 18:58:38.174: BGP: 2.2.2.2 passive OPEN has ROUTE-REFRESH capability(new) for all address-families
*Dec 29 18:58:38.174: BGP: ses global 2.2.2.2 (0x10D379D8:0) pas Enhanced Refresh cap received in open message
*Dec 29 18:58:38.175: BGP: 2.2.2.2 passive OPEN has 4-byte ASN CAP for: 65002
*Dec 29 18:58:38.175: BGP: 2.2.2.2 passive rcvd OPEN w/ remote AS 65002, 4-byte remote AS 65002
```

### Connect → OpenSent → OpenConfirm → Established
```text
*Dec 29 18:58:38.175: BGP: ses global 2.2.2.2 (0x10D379D8:0) pas Adding topology IPv4 Unicast:base
*Dec 29 18:58:38.176: BGP: ses global 2.2.2.2 (0x10D379D8:0) pas Send OPEN
*Dec 29 18:58:38.176: BGP: ses global 2.2.2.2 (0x10D379D8:0) pas Building Enhanced Refresh capability
*Dec 29 18:58:38.176: BGP: 2.2.2.2 passive went from Connect to OpenSent
*Dec 29 18:58:38.177: BGP: 2.2.2.2 passive sending OPEN, version 4, my as: 65001, holdtime 180 seconds, ID 1010101
*Dec 29 18:58:38.177: BGP: 2.2.2.2 passive went from OpenSent to OpenConfirm
*Dec 29 18:58:38.186: BGP: 2.2.2.2 passive went from OpenConfirm to Established
*Dec 29 18:58:38.187: BGP: ses global 2.2.2.2 (0x10D379D8:1) pas Assigned ID
*Dec 29 18:58:38.187: BGP: nbr global 2.2.2.2 Stop Active Open timer as all topologies are allocated
*Dec 29 18:58:38.188: BGP: ses global 2.2.2.2 (0x10D379D8:1) Up
*Dec 29 18:58:38.189: %BGP-5-ADJCHANGE: neighbor 2.2.2.2 Up
```

---

## 4. Key Takeaways

| Log Message | What It Means |
| :--- | :--- |
| **`update-source NULL is not available`** | The interface set in `update-source` doesn't exist, is down, or has no IP yet. |
| **`open active, local address 1.1.1.1`** | Router is actively initiating TCP port 179 from `Loopback1` (`1.1.1.1`). |
| **`Connection refused by remote host`** | IP reachability works, but peer is not listening on TCP port 179 (shut down or not configured). |
| **`passive open to 1.1.1.1`** | Peer initiated the TCP connection; local router accepted it as the server. |
| **`Stop Active Open timer`** | Peering is `Established`; background retry timer is cancelled. |