# Activity 01: Inspecting and Filtering Network Traffic with Wireshark

## Scenario & Objective

In this lab, I analyzed a packet capture file (`sample.pcap`) containing network activity from a user accessing a website. My goal was to use Wireshark display filters to cut through background traffic, identify the source and destination IP addresses involved in the session, inspect the underlying network protocols layer by layer, and isolate specific application payload data.

---

## 1. Exploring the Packet Capture Overview

I began by loading `sample.pcap` in Wireshark to review the full capture of **200 packets**. In the main packet list, each row summarizes key metadata—packet number, timestamp, source and destination IP addresses, protocol, frame length, and a short payload summary (`Info`). Wireshark's color-coding immediately helped distinguish traffic types at a glance, such as light blue for DNS queries and light green for TCP/HTTP connections.

<p align="center">
  <img src="./Sample_pcap.png" alt="Wireshark main view of sample.pcap showing 200 captured packets across SSH, TCP, and DNS protocols" width="750">
</p>

Scanning through the capture, I located the first `Echo (ping) request` entry (Packet 16) and confirmed it used the **ICMP** protocol between `172.21.224.2` and `142.250.1.139`.

---

## 2. Filtering by IP Address and Inspecting Packet Layers

To narrow the capture down to traffic communicating with the target web server, I applied an IP display filter:

```text
ip.addr == 142.250.1.139
```

This reduced the view to just two traffic groups: light-pink **ICMP** echo requests/replies and light-green **TCP/HTTP** web session packets (showing a TCP three-way handshake, an HTTP `GET /` request, a `301 Moved Permanently` response, and connection teardown).

<p align="center">
  <img src="./IP_filter.png" alt="Wireshark display filtered by ip.addr == 142.250.1.139 showing ICMP ping traffic and TCP/HTTP session packets" width="750">
</p>

Next, I opened the first TCP packet in the filtered view (**Packet 64**) to inspect each encapsulated layer in the packet details pane alongside its raw hexadecimal and ASCII bytes:

- **Frame:** Showed the full capture metadata—**74 bytes on wire** (592 bits) and arrival timing.
- **Ethernet II:** Revealed the Layer 2 hardware addresses (`Src: 42:01:ac:15:e0:02`) and encapsulated IPv4 type.
- **Internet Protocol Version 4 (IPv4):** Confirmed the Layer 3 source (`172.21.224.2`), destination (`142.250.1.139`), and encapsulated transport protocol.
- **Transmission Control Protocol (TCP):** Confirmed source port `49652`, **destination port `80`** (HTTP), sequence number `0`, and the `[SYN]` flag initiating the handshake.

<p align="center">
  <img src="./packet_details_pane.png" alt="Packet details pane for Packet 64 showing Frame, Ethernet II, IPv4, and TCP destination port 80 with raw hex bytes" width="750">
</p>

---

## 3. Filtering by Directional IP and MAC Address

To separate traffic directionally, I tested source-only and destination-only filters against the remote host:

```text
ip.src == 142.250.1.139
ip.dst == 142.250.1.139
```

- `ip.src` isolated only incoming traffic sent *from* `142.250.1.139`.
- `ip.dst` isolated only outgoing traffic sent *to* `142.250.1.139`.

I then filtered at Layer 2 using the host's hardware MAC address to view all traffic tied to that network interface regardless of protocol:

```text
eth.addr == 42:01:ac:15:e0:02
```

Inspecting the Ethernet II and IPv4 layers confirmed `42:01:ac:15:e0:02` as the local source MAC communicating with gateway MAC `42:01:ac:15:e0:01`. Drilling into the IPv4 subtree on the DNS query packet (Packet 9) showed a **20-byte header**, a **Time to Live (TTL) of 64**, and **UDP (17)** as the encapsulated protocol.

<p align="center">
  <img src="./Ethernet_addr_filter.png" alt="Wireshark filtered by eth.addr == 42:01:ac:15:e0:02 with Ethernet II and IPv4 protocol details expanded" width="750">
</p>

---

## 4. Examining DNS Queries and Responses

Since DNS lookups run over UDP port 53, I filtered specifically for name resolution traffic:

```text
udp.port == 53
```

- Inspecting the first DNS packet (**Packet 9**) under **Domain Name System (query) → Queries** showed the host (`172.21.224.2`) querying the local resolver (`169.254.169.254`) for the A record of **`opensource.google.com`**.
- Inspecting the fourth DNS packet (**Packet 12**) under **Answers** revealed the resolved IPv4 addresses returned for `opensource.google.com`, including **`142.250.1.139`**, `142.250.1.138`, `142.250.1.102`, and `142.250.1.113`—directly linking the domain name to the IP address investigated earlier.

<p align="center">
  <img src="./UDP_port_filter.png" alt="Wireshark filtered by udp.port == 53 displaying the DNS query for opensource.google.com" width="750">
</p>

---

## 5. Inspecting TCP Port 80 Traffic and Searching Payloads

Next, I isolated unencrypted HTTP web traffic using:

```text
tcp.port == 80
```

Examining the first packet in the filtered results (**Packet 37**) gave the following layer details:

| Packet Field | Observed Value |
| :--- | :--- |
| **Frame Length** | `54 bytes` |
| **IPv4 Header Length** | `20 bytes` |
| **Time to Live (TTL)** | `64` |
| **Source IP Address** | `172.21.224.2` |
| **Destination IP Address** | `169.254.169.254` |
| **Transport Protocol & Ports** | `TCP (6)` — `56664 → 80 [ACK]` |

<p align="center">
  <img src="./TCP_port_Filter.png" alt="Wireshark filtered by tcp.port == 80 showing Frame 37 details including 54-byte frame length, 20-byte IPv4 header, TTL 64, and destination 169.254.169.254" width="750">
</p>

Finally, I searched directly inside TCP packet payloads for a specific text string to see which tool generated the web requests:

```text
tcp contains "curl"
```

This surfaced two HTTP `GET / HTTP/1.1` requests (**Packet 67** to `142.250.1.139` and **Packet 148** to `142.250.1.102`). Reviewing the raw ASCII payload confirmed both requests targeted `Host: opensource.google.com` using **`User-Agent: curl/7.74.0`**.

<p align="center">
  <img src="./TCP_contains_CURL.png" alt="Wireshark filtered by tcp contains curl showing HTTP GET requests to opensource.google.com with User-Agent curl/7.74.0" width="750">
</p>

---

## Summary of Filters Used

| Wireshark Filter | Purpose |
| :--- | :--- |
| `ip.addr == 142.250.1.139` | Match packets where the IP is either source or destination |
| `ip.src == 142.250.1.139` / `ip.dst == 142.250.1.139` | Isolate traffic strictly from or to a specific IP |
| `eth.addr == 42:01:ac:15:e0:02` | Filter all frames involving a specific MAC address |
| `udp.port == 53` | Isolate DNS queries and responses |
| `tcp.port == 80` | Isolate HTTP web traffic on port 80 |
| `tcp contains "curl"` | Search TCP packet payloads for a specific text string |

## Key Takeaway

By combining IP, MAC, port, and payload-text filters in Wireshark, I was able to reconstruct the full browsing sequence inside `sample.pcap`—tracing a DNS lookup for `opensource.google.com` to its resolved IP (`142.250.1.139`), verifying the ICMP ping and TCP handshake on port 80, and confirming the HTTP requests were issued with `curl/7.74.0`.