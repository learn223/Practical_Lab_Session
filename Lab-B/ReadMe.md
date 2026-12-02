# Lab B: Inspecting a Sample Packet Capture

**Objective:** Learning how defenders use packet analysis to understand normal and unusual network activity.

## Tasks:
1.  Open the authorised sample capture in wireshark
2. Identify the source and destination IP addresses in packets
3. Identify common protocols such as DNS, TCP, IJDP, HTTP or TLS where present.
4. Inspect a DNS query and the queried domain in the training capture.
5. Compare unencrypted application traffic with traffic, if both are present. Do not attempt to decrypt traffic or collect other users' credentials.
6. Identify one pattem that and one that would merit further investigation

## Tool & Environment
* **Wireshark:** Analyzed a `.pcapng` capture file generated on my own isolated lab device.
* **Privacy Note:** Sensitive or personal network details have been redacted where applicable.
---

## Packet Analysis Summary

| Filter | What it Shows | Recorded Observations (IPs, Ports, Details) |
| :--- | :--- | :--- |
| `dns` | Domain Name System lookups | **Queried Domain:** `example.com`<br>**Source IP:** `10.92.154.58` → **Dest. IP:** `10.92.154.228` |
| `http` | Unencrypted web traffic | **Method/Status:** `GET / HTTP/1.1`<br>**Source IP:** `10.92.154.58` → **Dest. IP:** `172.66.147.243`<br>**Notes:** Headers and page content are visible in plaintext. |
| `tls` | Encrypted web traffic (HTTPS) | **Packet Type:** `Client Hello`<br>**Source IP:** `10.92.154.58` → **Dest. IP:** `172.66.147.243`<br>**Notes:** Payload is unreadable (`Encrypted Application Data`). |
| `tcp` / `udp` / `icmp` | Transport & control protocols | **Observed:** `TCP 3-way handshake on port 443; UDP port 53 for DNS` |

---

## Packet Evidence & Explanations

### 1. DNS Query Packet
![DNS packet](evidence/dns-packet.jpg)
* **Explanation:** This packet shows a standard DNS query from my lab host (`10.92.154.58`) to the local DNS resolver (`10.92.154.228`) requesting the IP address for `example.com` over UDP port 53.

### 2. Unencrypted Traffic (HTTP)
![HTTP packet](evidence/http-packet.jpg)
* **Explanation:** `This packet shows an unencrypted HTTP request to http://example.com on TCP port 80. Request headers, host details, and response data are readable in plaintext.`

### 3. Encrypted Traffic (TLS)
![TLS packet](evidence/tls-packet.jpg)
* **Explanation:** `This packet shows an HTTPS session over TCP port 443. While the initial TLS handshake reveals the destination domain via SNI, the actual application data is encrypted and unreadable.`

---

## Unencrypted vs. TLS Traffic Comparison
* **Unencrypted (`HTTP`):** Data travels in plaintext over TCP port 80. Anyone monitoring the local network can read URLs, headers, and payload content directly in Wireshark.
* **Encrypted (`TLS`):** Data travels over TCP port 443 using Transport Layer Security. Wireshark can see connection metadata (IPs, ports, and handshake details), but the actual web content is protected as `Encrypted Application Data`.

---

## Pattern Identification

* **Benign Pattern:** `A single DNS lookup for example.com followed by a clean TCP 3-way handshake and TLS-encrypted traffic to the resolved IP. This matches expected, user-initiated web browsing.`
* **Pattern Meriting Further Investigation:** `Unencrypted HTTP traffic transmitting data in plaintext over port 80, which exposes traffic to interception on a shared network. / OR: Repeated failed TCP SYN attempts or regular periodic requests to an unfamiliar IP/domain.`