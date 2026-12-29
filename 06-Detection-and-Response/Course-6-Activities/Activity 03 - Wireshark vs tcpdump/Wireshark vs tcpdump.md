# Activity 03: Comparing Network Protocol Analyzers — Wireshark vs. `tcpdump`

## Scenario & Objective

In this activity, I researched and compared two of the most widely used network protocol analyzers in cybersecurity: **Wireshark** and **`tcpdump`**. My goal was to break down how each tool handles packet capture and analysis, highlight their key differences and shared capabilities, and clarify when a security analyst should reach for one over the other.

---

## Side-by-Side Comparison

| Dimension | Wireshark | `tcpdump` |
| :--- | :--- | :--- |
| **License & Cost** | Free and open-source (GPLv2) | Free and open-source (BSD 3-Clause) |
| **User Interface** | Graphical User Interface (GUI) with color-coded packets, expandable protocol trees, and built-in graphs (also includes CLI companion `tshark`) | Strictly Command-Line Interface (CLI) outputting text and optional hex/ASCII dumps directly in the terminal |
| **Platform & Setup** | Cross-platform (Windows, macOS, Linux); requires a graphical desktop environment | Native to Linux/Unix and macOS (Windows equivalent is WinDump); often pre-installed on servers and works over headless SSH |
| **Filtering Capabilities** | Supports both BPF capture filters and a rich **display filter** engine (e.g., `tcp contains "curl"`, `http.request`) | Uses Berkeley Packet Filter (BPF) syntax directly in command flags (e.g., `port 80`, `host 142.250.1.139`) |
| **Resource Footprint** | Heavier memory and CPU usage; can lag on very large multi-gigabyte `.pcap` files | Extremely lightweight with minimal CPU/RAM overhead; well-suited for busy production servers |
| **Primary Analyst Use Case** | Deep-dive forensic inspection, visual protocol dissection, TCP stream reassembly, and reporting | Fast live triage on remote Linux servers, scripted/automated captures, and collecting `.pcap` files quietly (`-nn`) |
| **Key Limitations** | Cannot run its GUI natively on headless servers; larger attack surface if run with elevated privileges | Steeper command-flag learning curve; harder to visually parse complex application-layer traffic or follow multi-packet streams |

---

## Key Differences

### Where Wireshark Stands Out
- **Visual Deep-Packet Inspection:** Wireshark breaks every packet into clickable protocol layers (Frame, Ethernet II, IPv4, TCP/UDP, HTTP/DNS) alongside raw hex/ASCII bytes and color-coding rules, making anomalies much easier to spot quickly.
- **Advanced Post-Capture Analysis:** Features like *Follow TCP Stream*, protocol hierarchy statistics, conversation summaries, and flexible display filters let analysts slice large captures interactively without re-running commands.
- **Cross-Platform GUI Accessibility:** Analysts on Windows, macOS, or Linux desktops can inspect captures immediately without memorizing complex CLI flags.

### Where `tcpdump` Stands Out
- **Headless & Remote Server Readiness:** Because `tcpdump` runs purely in a terminal, it works seamlessly over SSH on Linux servers, routers, and containers where no GUI exists.
- **Low Overhead & Scriptability:** Its tiny resource footprint makes it safe to run in the background on live systems (e.g., `sudo tcpdump -i eth0 -nn -w capture.pcap`), and it integrates easily into Bash scripts and automated incident-response playbooks.
- **Minimal Stealth Footprint:** Passing `-nn` disables DNS and port-name resolution, keeping captures fast and avoiding outbound lookups that could alert an attacker.

---

## Venn Diagram 

<p align="center">
  <img src="./Venn_diagram_comparison.png" alt="Venn Diagram for Visualization" width="750">
</p>

---

## Core Similarities

1. **Both Are Open-Source Network Protocol Analyzers:** Both tools are free, community-maintained, and trusted industry standards for capturing and inspecting network traffic.
2. **Interchangeable `.pcap` File Format:** Both rely on the `libpcap` (or `Npcap` on Windows) packet capture library and read/write standard `.pcap` files—meaning a capture saved by `tcpdump` opens cleanly in Wireshark and vice versa.
3. **Live Capture & Offline Analysis:** Both can monitor live traffic on a specific network interface or inspect previously saved capture files for post-incident forensics.
4. **Protocol & BPF Filtering Support:** Both let analysts filter traffic by IP address, port, protocol, or host using Berkeley Packet Filter (BPF) expressions to cut through background noise.
5. **Hexadecimal & ASCII Payload Visibility:** Both can display raw packet bytes in hex and ASCII (via Wireshark's packet bytes pane or `tcpdump -X`), allowing analysts to inspect cleartext headers, commands, or suspicious payload strings.

---

## How Analysts Use Them Together

In practice, Wireshark and `tcpdump` complement each other rather than compete. A common incident-response workflow is to SSH into a Linux server, capture targeted traffic quietly with `tcpdump` (`-nn -w capture.pcap`), transfer the `.pcap` file to an analyst workstation, and open it in **Wireshark** to visually filter, reconstruct streams, and document the findings.