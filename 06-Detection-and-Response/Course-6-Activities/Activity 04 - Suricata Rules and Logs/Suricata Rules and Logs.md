# Activity 04: Examining Suricata Rules, Alerts, and Logs

## Objective
In this lab, I worked with **Suricata**—an open-source Network Intrusion Detection System (NIDS), Intrusion Prevention System (IPS), and network analysis engine—to inspect a custom detection rule, run it against a packet capture (`sample.pcap`), and analyze the generated alert logs (`fast.log` and `eve.json`) using Linux CLI utilities and `jq`.

## Scenario & Lab Files
Acting as a security analyst monitoring organizational network traffic, I tested custom detection logic against captured traffic using the following files:

| File | Location | Purpose |
| :--- | :--- | :--- |
| `sample.pcap` | `/home/analyst/` | Sample packet capture used to replay and test detection rules repeatably. |
| `custom.rules` | `/home/analyst/` | Custom Suricata signature file containing the HTTP detection rule. |
| `fast.log` | `/var/log/suricata/` | Lightweight, single-line alert log (deprecated for deep IR/threat hunting, useful for quick QA checks). |
| `eve.json` | `/var/log/suricata/` | Suricata's primary structured JSON log containing rich alert metadata, HTTP fields, and flow telemetry. |

---

## Task 1: Examining a Custom Suricata Rule

I started by inspecting the prewritten rule in `custom.rules`:

```bash
analyst@d6b0c4f421d4:~$ cat custom.rules
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"GET on wire"; flow:established,to_server; content:"GET"; http_method; sid:12345; rev:3;)
```

<p align="center">
  <img src="./custom_rules.png" alt="Viewing custom.rules in the terminal with cat" width="750">
</p>

### Anatomy of the Rule
A Suricata signature is divided into three parts: **Action**, **Header**, and **Rule Options**.

1. **Action (`alert`)**
   - Defines what Suricata does when all conditions match. Here, `alert` logs an alert while allowing the packet through.
   - Other common actions include `drop` (alerts and drops traffic in IPS mode), `reject` (drops the packet and sends a TCP reset), and `pass` (overrides other rules to allow specific traffic).
   - **Rule Evaluation Order:** Regardless of load order, Suricata evaluates actions in the default priority order: `pass` → `drop` → `reject` → `alert`.

2. **Header (`http $HOME_NET any -> $EXTERNAL_NET any`)**
   - **Protocol:** `http` restricts inspection to HTTP traffic.
   - **Source & Destination:** `$HOME_NET` (defined in `/etc/suricata/suricata.yaml` as `172.21.224.0/20`) on `any` port going outbound (`->`) to `$EXTERNAL_NET` on `any` port.

3. **Rule Options**
   - `msg:"GET on wire";` — Human-readable alert message written to the logs.
   - `flow:established,to_server;` — Matches only established connections moving from client to server.
   - `content:"GET"; http_method;` — Inspects the HTTP method field specifically for `GET` requests.
   - `sid:12345;` — Unique Signature ID identifying the rule.
   - `rev:3;` — Revision number tracking the rule version.

---

## Task 2: Triggering the Custom Rule and Inspecting `fast.log`

First, I confirmed that `/var/log/suricata` was empty, then ran Suricata against `sample.pcap` using my custom rule file:

```bash
analyst@d6b0c4f421d4:~$ ls -l /var/log/suricata
total 0
analyst@d6b0c4f421d4:~$ sudo suricata -r sample.pcap -S custom.rules -k none
i: suricata: This is Suricata version 7.0.10 RELEASE running in USER mode
i: threads: Threads created -> RX: 1 W: 1 FM: 1 FR: 1   Engine started.
i: suricata: Signal Received.  Stopping engine.
i: pcap: read 1 file, 200 packets, 54238 bytes
```

<p align="center">
  <img src="./Output_from_custom.png" alt="Running Suricata 7.0.10 against sample.pcap with custom.rules" width="750">
</p>

- `-r sample.pcap` reads packets offline from the capture file.
- `-S custom.rules` loads only the specified custom rules file.
- `-k none` disables checksum validation (standard when replaying test `.pcap` files).

Suricata processed **200 packets (54,238 bytes)** and generated four log files in `/var/log/suricata`:

```bash
analyst@d6b0c4f421d4:~$ ls -l /var/log/suricata
total 16
-rw-r--r-- 1 root root 1673 Jan  1 17:32 eve.json
-rw-r--r-- 1 root root  292 Jan  1 17:32 fast.log
-rw-r--r-- 1 root root 4029 Jan  1 17:32 stats.log
-rw-r--r-- 1 root root 2008 Jan  1 17:32 suricata.log
```

<p align="center">
  <img src="./File_check.png" alt="Listing generated Suricata log files in /var/log/suricata" width="750">
</p>

Next, I read `fast.log` to verify whether the rule triggered:

```bash
analyst@d6b0c4f421d4:~$ cat /var/log/suricata/fast.log
11/23/2022-12:38:34.624866  [**] [1:12345:3] GET on wire [**] [Classification: (null)] [Priority: 3] {TCP} 172.21.224.2:49652 -> 142.250.1.139:80
11/23/2022-12:38:58.958203  [**] [1:12345:3] GET on wire [**] [Classification: (null)] [Priority: 3] {TCP} 172.21.224.2:58494 -> 142.250.1.102:80
```

<p align="center">
  <img src="./Fast_log_Output.png" alt="Two GET on wire alerts displayed in fast.log" width="750">
</p>

Both alerts matched `[1:12345:3]` (`gid:1`, `sid:12345`, `rev:3`) with `Priority: 3`, showing outbound TCP traffic on port 80 from internal host `172.21.224.2` to two external IPs (`142.250.1.139` and `142.250.1.102`).

---

## Task 3: Analyzing Detailed Telemetry in `eve.json`

While `fast.log` confirmed the rule worked, `eve.json` captures the full application-layer and flow context needed for an actual investigation.

### 1. Raw vs. Pretty-Printed JSON Output
Viewing `eve.json` directly with `cat` outputs dense, single-line JSON records that are hard to read quickly:

```bash
analyst@d6b0c4f421d4:~$ cat /var/log/suricata/eve.json
{"timestamp":"2022-11-23T12:38:34.624866+0000","flow_id":695532181289697,"pcap_cnt":70,"event_type":"alert","src_ip":"172.21.224.2","src_port":49652,"dest_ip":"142.250.1.139","dest_port":80,"proto":"TCP","pkt_src":"wire/pcap","tx_id":0,"alert":{"action":"allowed","gid":1,"signature_id":12345,"rev":3,"signature":"GET on wire","category":"","severity":3},"http":{"hostname":"opensource.google.com","url":"/","http_user_agent":"curl/7.74.0","http_content_type":"text/html","http_method":"GET","protocol":"HTTP/1.1","status":301,"redirect":"[https://opensource.google/](https://opensource.google/)","length":223},"app_proto":"http","direction":"to_server","flow":{"pkts_toserver":4,"pkts_toclient":3,"bytes_toserver":357,"bytes_toclient":788,"start":"2022-11-23T12:38:34.620693+0000","src_ip":"172.21.224.2","dest_ip":"142.250.1.139","src_port":49652,"dest_port":80}}
{"timestamp":"2022-11-23T12:38:58.958203+0000","flow_id":726725965263436,"pcap_cnt":151,"event_type":"alert","src_ip":"172.21.224.2","src_port":58494,"dest_ip":"142.250.1.102","dest_port":80,"proto":"TCP","pkt_src":"wire/pcap","tx_id":0,"alert":{"action":"allowed","gid":1,"signature_id":12345,"rev":3,"signature":"GET on wire","category":"","severity":3},"http":{"hostname":"opensource.google.com","url":"/","http_user_agent":"curl/7.74.0","http_content_type":"text/html","http_method":"GET","protocol":"HTTP/1.1","status":301,"redirect":"[https://opensource.google/](https://opensource.google/)","length":223},"app_proto":"http","direction":"to_server","flow":{"pkts_toserver":4,"pkts_toclient":3,"bytes_toserver":357,"bytes_toclient":797,"start":"2022-11-23T12:38:58.955636+0000","src_ip":"172.21.224.2","dest_ip":"142.250.1.102","src_port":58494,"dest_port":80}}
```

<p align="center">
  <img src="./Messy_format_log.png" alt="Raw unformatted eve.json output via cat" width="750">
</p>

To make the JSON readable, I piped `eve.json` through `jq .` and `less`:

```bash
analyst@d6b0c4f421d4:~$ jq . /var/log/suricata/eve.json | less
```

```json
{
  "timestamp": "2022-11-23T12:38:34.624866+0000",
  "flow_id": 695532181289697,
  "pcap_cnt": 70,
  "event_type": "alert",
  "src_ip": "172.21.224.2",
  "src_port": 49652,
  "dest_ip": "142.250.1.139",
  "dest_port": 80,
  "proto": "TCP",
  "pkt_src": "wire/pcap",
  "tx_id": 0,
  "alert": {
    "action": "allowed",
    "gid": 1,
    "signature_id": 12345,
    "rev": 3,
    "signature": "GET on wire",
    "category": "",
    "severity": 3
  },
  "http": {
    "hostname": "opensource.google.com",
    "url": "/",
    "http_user_agent": "curl/7.74.0",
    "http_content_type": "text/html",
    "http_method": "GET",
    "protocol": "HTTP/1.1",
    "status": 301,
    "redirect": "[https://opensource.google/](https://opensource.google/)",
    "length": 223
  },
  "app_proto": "http",
  "direction": "to_server",
  "flow": {
    "pkts_toserver": 4,
    "pkts_toclient": 3,
    "bytes_toserver": 357,
    "bytes_toclient": 788,
    "start": "2022-11-23T12:38:34.620693+0000",
    "src_ip": "172.21.224.2",
    "dest_ip": "142.250.1.139",
    "src_port": 49652,
    "dest_port": 80
  }
}
```

<p align="center">
  <img src="./Neat_Format_Log.png" alt="Formatted eve.json alert output using jq and less" width="750">
</p>

Unlike `fast.log`, `eve.json` immediately revealed that both alerts were `curl/7.74.0` HTTP `GET` requests to `opensource.google.com` receiving a `301` redirect to `https://opensource.google/`.

### 2. Extracting Targeted Fields & Correlating Flows with `jq`
To pull only the high-signal triage fields (`timestamp`, `flow_id`, `alert.signature`, `proto`, and `dest_ip`) into compact arrays, I ran:

```bash
analyst@d6b0c4f421d4:~$ jq -c "[.timestamp,.flow_id,.alert.signature,.proto,.dest_ip]" /var/log/suricata/eve.json
["2022-11-23T12:38:34.624866+0000",695532181289697,"GET on wire","TCP","142.250.1.139"]
["2022-11-23T12:38:58.958203+0000",726725965263436,"GET on wire","TCP","142.250.1.102"]
```

<p align="center">
  <img src="./Specific_extract.png" alt="Extracting specific fields from eve.json using jq -c" width="750">
</p>

Because Suricata assigns every network flow a unique `flow_id`, all related events (alerts, HTTP logs, DNS, flow summaries) can be correlated in one query:

```bash
jq "select(.flow_id==695532181289697)" /var/log/suricata/eve.json
```

---

## Key Investigation Findings

| Metric / Field | Finding |
| :--- | :--- |
| **Total Packets Processed** | `200` packets (`54,238` bytes) via Suricata `7.0.10 RELEASE` |
| **Alert Signature (First Entry)** | `GET on wire` (`sid:12345`, `rev:3`) |
| **Severity (First Alert)** | `3` |
| **Destination IP (Last Event)** | `142.250.1.102` (Port `80`, TCP) |
| **Observed Flow IDs** | `695532181289697` (`142.250.1.139`) and `726725965263436` (`142.250.1.102`) |
| **Application-Layer Context** | `curl/7.74.0` HTTP `GET /` to `opensource.google.com` → `301` redirect to `https://opensource.google/` |

## Takeaways
- **Rule testing workflow:** Replaying `.pcap` files with `sudo suricata -r <pcap> -S <rules> -k none` lets an analyst validate custom signatures safely before deploying them to live sensors.
- **`fast.log` vs. `eve.json`:** `fast.log` is handy for verifying alert counts during rule QA, while `eve.json` paired with `jq` provides the structured HTTP metadata and `flow_id` correlation required for real incident triage and SIEM ingestion.