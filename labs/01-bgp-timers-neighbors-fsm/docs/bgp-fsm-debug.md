# BGP Finite State Machine (FSM) — Lab Debug Note

**Topology:** R2 (`10.1.0.2`, AS `65002`) ↔ R1 (`10.1.0.1`, AS `65001`)  
**Debug Command:** `debug ip bgp` (stop with `undebug all` or `u all`)

---

## 1. Active Open vs. Passive Open

Because BGP runs over **TCP port 179**, one router initiates the connection (client) and the other accepts it (server):

* **`open active` (Client Role):** This router is actively initiating the outgoing TCP connection (`SYN` to neighbor port 179).
  * *Example:* `10.1.0.1 open active, local address 10.1.0.2`
  * *Retry message:* `open active delayed 11264ms` means the outgoing TCP attempt failed, so R2 backs off before trying again (up to 35s with 60% jitter).
* **`passive open` (Server Role):** This router accepts an incoming TCP connection started by the peer.
  * *Example:* `10.1.0.1 passive open to 10.1.0.2`

> Once the session reaches **Established**, active vs. passive no longer matters—both peers behave equally.

---

## 2. Phase 1: Failed Attempts (Peer Shut Down)

When R1 was administratively shut down (`neighbor 10.1.0.2 shutdown`), it was not listening on TCP port 179 and returned a TCP Reset (`Connection refused`).

```text
17:26:30.326: BGP: 10.1.0.1 active went from Idle to Active
17:26:30.326: BGP: 10.1.0.1 open active, local address 10.1.0.2
17:26:30.332: BGP: 10.1.0.1 open failed: Connection refused by remote host
17:26:30.332: BGP: 10.1.0.1 Active open failed - tcb is not available, open active delayed 11264ms (35000ms max, 60% jitter)
17:26:30.335: BGP: 10.1.0.1 active went from Active to Idle
```

* **`Idle` → `Active`:** Retry timer expired; R2 attempts an outgoing TCP session.
* **`Connection refused by remote host`:** Peer refused port 179 (neighbor is shut down or unreachable).
* **`tcb is not available`:** No TCP Control Block could be formed.
* **`Active` → `Idle`:** Session resets and waits for the randomized retry timer before trying again.

---

## 3. Phase 2: Successful Peering (Peer Re-enabled)

When R1 came back up (`no neighbor 10.1.0.2 shutdown`), R1 initiated TCP to R2. R2 switched to **`passive`** mode.

### Idle → Connect
```text
17:27:19.594: BGP: 10.1.0.1 passive open to 10.1.0.2
17:27:19.595: BGP: 10.1.0.1 passive went from Idle to Connect
```
* R1's TCP 3-way handshake succeeded to `10.1.0.2`.

### Receiving `OPEN` (Message Type 1)
```text
17:27:19.600: BGP: 10.1.0.1 passive rcv message type 1, length (excl. header) 38
17:27:19.601: BGP: 10.1.0.1 passive rcv OPEN, version 4, holdtime 120 seconds
17:27:19.604: BGP: 10.1.0.1 passive rcvd OPEN w/ remote AS 65001, 4-byte remote AS 65001
```
* **Version:** `4`
* **Holdtime:** `120` seconds
* **Remote AS:** `65001`
* **Capabilities:** IPv4 Unicast (`afi/safi: 1/1`), Route-Refresh, Enhanced Refresh, 4-byte ASN.

### Connect → OpenSent
```text
17:27:19.605: BGP: ses global 10.1.0.1 (0x11E1E9D0:0) pas Send OPEN
17:27:19.606: BGP: 10.1.0.1 passive went from Connect to OpenSent
17:27:19.606: BGP: 10.1.0.1 passive sending OPEN, version 4, my as: 65002, holdtime 120 seconds, ID AC100002
```
* R2 sends its own `OPEN` (AS `65002`, holdtime `120`, Router ID `AC100002` in hex).

### OpenSent → OpenConfirm
```text
17:27:19.606: BGP: 10.1.0.1 passive went from OpenSent to OpenConfirm
```
* Both `OPEN` parameters are validated; R2 waits for a `KEEPALIVE` from R1.

### OpenConfirm → Established
```text
17:27:19.614: BGP: 10.1.0.1 passive went from OpenConfirm to Established
17:27:19.615: BGP: nbr global 10.1.0.1 Stop Active Open timer as all topologies are allocated
17:27:19.616: %BGP-5-ADJCHANGE: neighbor 10.1.0.1 Up
```
* `KEEPALIVE` received, retry timer stopped, and neighbor is **Up** (ready to exchange `UPDATE` messages).

---

## 4. Quick FSM State Reference

| State | Meaning |
| :--- | :--- |
| **`Idle`** | Waiting for retry timer (`active`) or incoming TCP session (`passive`). |
| **`Active`** | Trying to initiate TCP port 179; loops back to `Idle` if refused. |
| **`Connect`** | TCP connection established; waiting for / receiving `OPEN`. |
| **`OpenSent`** | Local `OPEN` message sent to peer. |
| **`OpenConfirm`** | `OPEN` messages matched; waiting for peer `KEEPALIVE`. |
| **`Established`** | `KEEPALIVE` received; peering is **Up** and exchanging routes. |

---

## 5. Useful Lab Commands

* Shut down neighbor: `neighbor <ip> shutdown`
* Re-enable neighbor: `no neighbor <ip> shutdown`
* Enable debug: `debug ip bgp` (use `terminal monitor` on SSH/Telnet)
* Disable debug: `undebug all`
* Verify state: `show bgp ipv4 unicast summary`
