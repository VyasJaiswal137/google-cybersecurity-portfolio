# Module 2: Network Monitoring, Packet Captures, and `tcpdump`

## 1. Maintaining Awareness with Network Monitoring

Every email sent, video streamed, or webpage loaded generates **network traffic** (the volume and type of data moving across a network, such as HTTP) and **network data** (the actual information exchanged between devices). Because networks are naturally noisy, analysts rely on **network monitoring** to build situational awareness and spot **Indicators of Compromise (IoCs)** before an intrusion escalates.

### Establishing a Baseline
A **baseline** is a reference point of normal, expected network behavior—covering typical source/destination IPs, data volumes, active ports, and business-hour patterns. You can't reliably spot an anomaly unless you know what "normal" looks like first.

### Key Components to Monitor
- **Flow Analysis:** Tracks how traffic moves across packets, protocols, and ports. While protocols usually map to standard ports (like HTTPS on port `443`), attackers often pair protocols with non-standard ports (such as running HTTPS over port `8088`) to hide **Command and Control (C2)** traffic between a compromised host and their own server. Watching for unapproved ports and port-protocol mismatches helps catch C2 channels early.
- **Packet Payload Information:** Inspects the actual data carried inside packets (after decryption, when encrypted) to detect unusual transfers—such as sensitive internal files leaving the network during a **data exfiltration** attempt.
- **Temporal Patterns:** Tracks *when* traffic happens. If a North American office normally sees heavy traffic from 9:00 a.m. to 5:00 p.m., a sudden spike in outbound data at 2:00 a.m. is off-baseline and warrants immediate investigation.

### SOC vs. NOC

| Unit | Primary Focus | Typical Responsibilities |
| :--- | :--- | :--- |
| **SOC** (*Security Operations Center*) | Security detection and incident response | Monitoring for threats, investigating IoCs, triaging alerts, and containing attacks |
| **NOC** (*Network Operations Center*) | Network performance and availability | Monitoring uptime, troubleshooting latency or outages, and keeping infrastructure healthy |

### Core Monitoring Tools
- **Intrusion Detection Systems (IDS):** Automated monitoring that inspects packet payloads against known threat patterns (like malware or phishing) and alerts analysts on deviations.
- **Network Protocol Analyzers (Packet Sniffers):** Tools like **Wireshark**, **`tcpdump`**, and **TShark** used to capture and manually dissect packet traffic in detail.

---

## 2. Packets, Protocol Analyzers, and Packet Captures

### Anatomy of a Data Packet
Network intrusion detection starts at the packet level, since every file upload or web request is broken into packets, routed across the network, and reassembled at the destination.

1. **Header:** The routing and control metadata at the start of a packet (source/destination IP, length, protocol, IDs). A single packet typically wraps multiple headers (e.g., Ethernet, IP, TCP).
2. **Payload:** The actual data being delivered (such as the contents of an image or HTTP request).
3. **Footer (Trailer):** Placed at the end of a packet for error-checking (such as Ethernet's frame check sequence to detect corruption). Many protocols, including IP, do not use footers, and Ethernet footers are often stripped before capture.

### How Network Protocol Analyzers Work
Protocol analyzers can be used defensively for security investigations and troubleshooting bandwidth/performance bottlenecks—or maliciously by attackers trying to sniff unencrypted credentials. Under the hood, they work in two steps:

1. **Collection via the NIC:** A **Network Interface Card (NIC)** normally listens only to traffic addressed directly to its host. To see all visible traffic on a segment, the NIC is switched into **promiscuous mode** (wired) or **monitor mode** (wireless). Even then, the analyzer must be placed on the right network segment to actually observe traffic between other hosts.
2. **Binary-to-Readable Translation:** Raw packets arrive as binary (`0`s and `1`s); the analyzer decodes and formats them into structured, human-readable protocol fields.

> **Legal Note:** Intercepting or inspecting private network traffic without explicit authorization is illegal in most jurisdictions. Practice only on authorized lab environments or your own home network.

### Packet Capture Libraries & File Formats

| Library / Format | Platform / Ecosystem | Overview |
| :--- | :--- | :--- |
| **Libpcap** | Linux, macOS, Unix-like systems | Standard capture library and default `.pcap` format used by `tcpdump`. |
| **WinPcap** | Windows (legacy) | Older open-source Windows capture library; largely deprecated today. |
| **Npcap** | Windows (modern) | Maintained by the Nmap project; the modern Windows replacement for WinPcap. |
| **PCAPng** | Cross-platform | "Next-generation" capture format capable of capturing packets and storing rich metadata simultaneously. |

---

## 3. Investigating IPv4 and IPv6 Headers

The **Internet Protocol (IP)** handles addressing and routing packets across networks. Understanding IPv4 and IPv6 header fields helps analysts read captures in Wireshark or `tcpdump` quickly.

### IPv4 Header (13 Fields)

<p align="center">
  <img src="./IPV4_Header.png" alt="Diagram of the 13 IPv4 header fields from Version to Options" width="700">
</p>

| Field | Purpose |
| :--- | :--- |
| **Version** | Identifies the IP version (`4` for IPv4). |
| **Internet Header Length (IHL)** | Length of the IPv4 header, including any options. |
| **Type of Service (ToS)** | Indicates packet delivery priority. |
| **Total Length** | Combined length of the IPv4 header and payload. |
| **Identification** | Unique ID tying fragmented pieces back to the same original packet for reassembly. |
| **Flags** | Controls fragmentation (e.g., whether fragmentation is allowed or more fragments follow). |
| **Fragment Offset** | Indicates the exact position of a fragment so the receiver reassembles packets in order. |
| **Time to Live (TTL)** | Limits how many router hops a packet can traverse before being dropped, preventing infinite loops. |
| **Protocol** | Identifies the encapsulated upper-layer protocol (e.g., TCP, UDP, ICMP). |
| **Header Checksum** | Error-checking value verifying header integrity. |
| **Source Address** | IPv4 address of the sender. |
| **Destination Address** | IPv4 address of the intended receiver. |
| **Options** | Optional field used for extra routing or security settings. |

### IPv6 Header (8 Fields)

IPv6 streamlines the header to 8 fixed fields while dramatically expanding the available address space:

<p align="center">
  <img src="./IPV6_Header.png" alt="Diagram of the 8 IPv6 header fields from Version to Destination Address" width="700">
</p>

| Field | Purpose |
| :--- | :--- |
| **Version** | Identifies the IP version (`6` for IPv6). |
| **Traffic Class** | Equivalent to IPv4's ToS; specifies packet priority/class. |
| **Flow Label** | Identifies packets belonging to the same traffic flow from a source. |
| **Payload Length** | Size of the data portion following the IPv6 header. |
| **Next Header** | Identifies the protocol header immediately following IPv6 (e.g., TCP). |
| **Hop Limit** | Equivalent to IPv4's TTL; caps how many hops a packet can travel before being discarded. |
| **Source Address** | IPv6 address of the sender. |
| **Destination Address** | IPv6 address of the receiver. |

---

## 4. Overview of `tcpdump`

**`tcpdump`** is a lightweight, command-line network protocol analyzer pre-installed on most Linux distributions (and available on macOS/Unix). Because capturing live traffic requires elevated privileges, commands are run as `root` or prefixed with `sudo`.

> Note: Encrypted traffic captured by `tcpdump` remains unreadable unless decrypted with the appropriate private keys.

### Core Syntax
```bash
sudo tcpdump [-i interface] [option(s)] [expression(s)]
```
- Use `sudo tcpdump -D` first to list available interfaces.
- Use `-i any` to capture across all active interfaces on the host.
- Short flags are **case-sensitive** (`-w` and `-W` do completely different things) and can be written with or without a space before their value (`-c 3` and `-c3` are identical). Standalone flags can also be combined (e.g., `-vn`), as long as they don't take an immediate argument.

### Essential `tcpdump` Options

| Option | Purpose | Example |
| :--- | :--- | :--- |
| `-D` | List all available capture interfaces | `sudo tcpdump -D` |
| `-i <iface>` | Select the interface to sniff (`any` for all) | `sudo tcpdump -i eth0` |
| `-w <file>` | Write raw captured packets to a `.pcap` file | `sudo tcpdump -i any -w packetcapture.pcap` |
| `-r <file>` | Read packets back from a saved `.pcap` file | `sudo tcpdump -r packetcapture.pcap` |
| `-v`, `-vv`, `-vvv` | Increase output verbosity (shows IP/TCP header details) | `sudo tcpdump -r packetcapture.pcap -v` |
| `-c <N>` | Stop automatically after capturing `N` packets | `sudo tcpdump -i any -c 3` |
| `-n` / `-nn` | Disable hostname (`-n`) and port-name (`-nn`) resolution | `sudo tcpdump -r packetcapture.pcap -vn` |

**Why `-n` / `-nn` is Security Best Practice:**
1. **Accuracy:** Port-name lookups guess protocols by port number (assuming port `80` is always HTTP), which can be misleading when attackers run custom traffic on standard ports.
2. **Operational Security (OpSec):** Hostname resolution triggers **reverse DNS lookups**. Running a reverse lookup against an attacker's IP can show up in their DNS logs and tip them off that you're investigating them.

### Filter Expressions & Boolean Logic
Filter expressions narrow captures by protocol, IP, or port using `and`, `or`, and `not`:

```bash
# Filter for IPv6 traffic only
sudo tcpdump -i any -nn ip6

# Read IPv4 port 80 traffic from a saved capture
sudo tcpdump -r packetcapture.pcap -n 'ip and port 80'

# Group expressions with parentheses to control evaluation order
sudo tcpdump -r packetcapture.pcap -nn 'ip and (port 80 or port 443)'
```

*(Wrapping expressions in single or double quotes prevents the shell from misinterpreting parentheses or special characters.)*

### Interpreting Output
`tcpdump` prints one summary line per packet, starting with the capture timestamp followed by protocol, source/destination, and flags—for example, capturing a single verbose packet across all interfaces:

```bash
sudo tcpdump -i any -v -c 1
```