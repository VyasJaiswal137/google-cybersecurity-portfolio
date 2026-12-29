# Activity 02: Capturing and Filtering Network Traffic with `tcpdump`

## Scenario & Objective

In this lab, I worked on a Linux virtual machine (`analyst@d1d0961204b2`) to capture and inspect live network traffic from the command line using `tcpdump`. My objective was to identify available network interfaces, inspect live packet streams, capture targeted HTTP traffic into a `.pcap` file, and analyze both the verbose headers and raw hexadecimal/ASCII payloads from the saved capture.

---

## 1. Identifying Available Network Interfaces

Before capturing traffic, I checked which network interfaces were active on the host using `ifconfig`:

```bash
sudo ifconfig
```

```text
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1460
        inet 172.17.0.2  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:ac:11:00:02  txqueuelen 0  (Ethernet)
        RX packets 992  bytes 17023758 (16.2 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 633  bytes 55558 (54.2 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.255.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 60  bytes 9077 (8.8 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 60  bytes 9077 (8.8 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

This confirmed `eth0` (`172.17.0.2`, MAC `02:42:ac:11:00:02`) as the active Ethernet interface alongside the local loopback interface (`lo`). I also verified the capture interfaces directly through `tcpdump`, which is useful on systems where `ifconfig` is not installed:

```bash
sudo tcpdump -D
```

```text
1.eth0 [Up, Running, Connected]
2.any (Pseudo-device that captures on all interfaces) [Up, Running]
3.lo [Up, Running, Loopback]
4.bluetooth-monitor (Bluetooth Linux Monitor) [Wireless]
5.nflog (Linux netfilter log (NFLOG) interface) [none]
6.nfqueue (Linux netfilter queue (NFQUEUE) interface) [none]
7.dbus-system (D-Bus system bus) [none]
8.dbus-session (D-Bus session bus) [none]
```

---

## 2. Inspecting Live Network Traffic on `eth0`

Next, I captured a quick live sample of 5 verbose packets from `eth0`:

```bash
sudo tcpdump -i eth0 -v -c5
```

```text
tcpdump: listening on eth0, link-type EN10MB (Ethernet), snapshot length 262144 bytes
19:10:35.859585 IP (tos 0x0, ttl 64, id 13660, offset 0, flags [DF], proto TCP (6), length 122)
    d1d0961204b2.5000 > nginx-us-west1-c.c.qwiklabs-terminal-vms-prod-00.internal.56230: Flags [P.], cksum 0x591f (incorrect -> 0x41da), seq 3329380558:3329380628, ack 2999426985, win 499, options [nop,nop,TS val 685111037 ecr 1537874551], length 70
19:10:35.859925 IP (tos 0x0, ttl 63, id 14847, offset 0, flags [DF], proto TCP (6), length 52)
    nginx-us-west1-c.c.qwiklabs-terminal-vms-prod-00.internal.56230 > d1d0961204b2.5000: Flags [.], cksum 0x2cbf (correct), ack 70, win 507, options [nop,nop,TS val 1537874604 ecr 685111037], length 0
19:10:35.925347 IP (tos 0x0, ttl 64, id 62248, offset 0, flags [DF], proto UDP (17), length 71)
    d1d0961204b2.57984 > metadata.google.internal.domain: 47905+ PTR? 137.0.22.172.in-addr.arpa. (43)
19:10:35.930850 IP (tos 0x0, ttl 63, id 0, offset 0, flags [none], proto UDP (17), length 142)
    metadata.google.internal.domain > d1d0961204b2.57984: 47905 1/0/0 137.0.22.172.in-addr.arpa. PTR nginx-us-west1-c.c.qwiklabs-terminal-vms-prod-00.internal. (114)
19:10:35.931338 IP (tos 0x0, ttl 64, id 13661, offset 0, flags [DF], proto TCP (6), length 141)
    d1d0961204b2.5000 > nginx-us-west1-c.c.qwiklabs-terminal-vms-prod-00.internal.56230: Flags [P.], cksum 0x5932 (incorrect -> 0xd7b0), seq 70:159, ack 1, win 499, options [nop,nop,TS val 685111109 ecr 1537874604], length 89
5 packets captured
10 packets received by filter
0 packets dropped by kernel
```

### What the Output Shows
- **Header & Interface Info:** `tcpdump` listened on `eth0` (`EN10MB` Ethernet link type, 262,144-byte snapshot length).
- **IP Metadata (`-v`):** Each packet displays its timestamp, TTL (`64` outbound, `63` inbound), IP ID, `DF` (Don't Fragment) flag, transport protocol (`TCP (6)` or `UDP (17)`), and total packet length.
- **Traffic Flow & Name Resolution:** Because `-nn` was not used yet, `tcpdump` resolved IP addresses into hostnames—you can even see the reverse-DNS `PTR` lookup (`137.0.22.172.in-addr.arpa`) it triggered against `metadata.google.internal.domain`.
- **TCP Flags:** `Flags [P.]` indicates a Push + ACK packet transferring session data, while `Flags [.]` indicates a standard ACK.

---

## 3. Capturing Targeted HTTP Traffic to a `.pcap` File

To isolate web traffic without generating noisy DNS lookups (which can also tip off an adversary during a real investigation), I launched `tcpdump` in the background filtering specifically for **port 80** with `-nn` enabled, saving 9 packets to `capture.pcap`:

```bash
sudo tcpdump -i eth0 -nn -c9 port 80 -w capture.pcap &
```

Next, I generated HTTP traffic by requesting `opensource.google.com` with `curl`:

```bash
curl opensource.google.com
```

```html
<HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
<TITLE>301 Moved</TITLE></HEAD><BODY>
<H1>301 Moved</H1>
The document has moved
<A HREF="[https://opensource.google/](https://opensource.google/)">here</A>.
</BODY></HTML>
```

Once the 9 packets were captured, the background job completed cleanly (`9 packets captured`, `0 packets dropped by kernel`). I verified the saved file size and permissions with `ls`:

```bash
ls -l capture.pcap
```

```text
-rw-r--r-- 1 tcpdump tcpdump 1401 Dec 29 19:15 capture.pcap
```

---

## 4. Reading and Analyzing the Saved Packet Capture

### Verbose Header Analysis (`-v`)

I read `capture.pcap` back using `-nn` (keeping raw IP addresses and numeric ports) and `-v` to inspect the full TCP/HTTP exchange:

```bash
sudo tcpdump -nn -r capture.pcap -v
```

```text
reading from file capture.pcap, link-type EN10MB (Ethernet), snapshot length 262144
19:15:37.376330 IP (tos 0x0, ttl 64, id 1877, offset 0, flags [DF], proto TCP (6), length 60)
    172.17.0.2.60676 > 192.179.26.113.80: Flags [S], cksum 0x8766 (incorrect -> 0xdc5b), seq 2630969011, win 65320, options [mss 1420,sackOK,TS val 3655670444 ecr 0,nop,wscale 7], length 0
19:15:37.376987 IP (tos 0x0, ttl 126, id 0, offset 0, flags [DF], proto TCP (6), length 60)
    192.179.26.113.80 > 172.17.0.2.60676: Flags [S.], cksum 0x657d (correct), seq 204942445, ack 2630969012, win 65535, options [mss 1420,sackOK,TS val 2449255252 ecr 3655670444,nop,wscale 8], length 0
19:15:37.377018 IP (tos 0x0, ttl 64, id 1878, offset 0, flags [DF], proto TCP (6), length 52)
    172.17.0.2.60676 > 192.179.26.113.80: Flags [.], cksum 0x875e (incorrect -> 0x9222), ack 1, win 511, options [nop,nop,TS val 3655670445 ecr 2449255252], length 0
19:15:37.377135 IP (tos 0x0, ttl 64, id 1879, offset 0, flags [DF], proto TCP (6), length 137)
    172.17.0.2.60676 > 192.179.26.113.80: Flags [P.], cksum 0x87b3 (incorrect -> 0xfed0), seq 1:86, ack 1, win 511, options [nop,nop,TS val 3655670445 ecr 2449255252], length 85: HTTP, length 85
        GET / HTTP/1.1
        Host: opensource.google.com
        User-Agent: curl/7.88.1
        Accept: */*

19:15:37.377481 IP (tos 0x0, ttl 126, id 0, offset 0, flags [DF], proto TCP (6), length 52)
    192.179.26.113.80 > 172.17.0.2.60676: Flags [.], cksum 0x8fb1 (correct), ack 86, win 1051, options [nop,nop,TS val 2449255252 ecr 3655670445], length 0
19:15:37.385053 IP (tos 0x0, ttl 126, id 0, offset 0, flags [DF], proto TCP (6), length 590)
    192.179.26.113.80 > 172.17.0.2.60676: Flags [P.], cksum 0x54ba (correct), seq 1:539, ack 86, win 1051, options [nop,nop,TS val 2449255260 ecr 3655670445], length 538: HTTP, length 538
        HTTP/1.1 301 Moved Permanently
        Location: [https://opensource.google/](https://opensource.google/)
        Content-Type: text/html; charset=UTF-8
        X-Content-Type-Options: nosniff
        Date: Tue, 29 Dec 2026 19:15:37 GMT
        Expires: Tue, 29 Dec 2026 19:45:37 GMT
        Cache-Control: public, max-age=1800
        Server: sffe
        Content-Length: 223
        X-XSS-Protection: 0

        <HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
        <TITLE>301 Moved</TITLE></HEAD><BODY>
        <H1>301 Moved</H1>
        The document has moved
        <A HREF="[https://opensource.google/](https://opensource.google/)">here</A>.
        </BODY></HTML>
19:15:37.385088 IP (tos 0x0, ttl 64, id 1880, offset 0, flags [DF], proto TCP (6), length 52)
    172.17.0.2.60676 > 192.179.26.113.80: Flags [.], cksum 0x875e (incorrect -> 0x8fa7), ack 539, win 507, options [nop,nop,TS val 3655670453 ecr 2449255260], length 0
19:15:37.385435 IP (tos 0x0, ttl 64, id 1881, offset 0, flags [DF], proto TCP (6), length 52)
    172.17.0.2.60676 > 192.179.26.113.80: Flags [F.], cksum 0x875e (incorrect -> 0x8fa6), seq 86, ack 539, win 507, options [nop,nop,TS val 3655670453 ecr 2449255260], length 0
19:15:37.385741 IP (tos 0x0, ttl 126, id 0, offset 0, flags [DF], proto TCP (6), length 52)
    192.179.26.113.80 > 172.17.0.2.60676: Flags [F.], cksum 0x8d85 (correct), seq 539, ack 87, win 1051, options [nop,nop,TS val 2449255260 ecr 3655670453], length 0
```

This single 9-packet capture shows a complete TCP/HTTP lifecycle between `172.17.0.2:60676` and `192.179.26.113:80`:
1. **Packets 1–3:** Standard TCP three-way handshake (`[S]` → `[S.]` → `[.]`).
2. **Packet 4:** Plaintext HTTP `GET / HTTP/1.1` request for `opensource.google.com` sent by `curl/7.88.1`.
3. **Packets 5–7:** Server ACK followed by an `HTTP/1.1 301 Moved Permanently` redirect to `https://opensource.google/`, acknowledged by the client.
4. **Packets 8–9:** Connection teardown (`[F.]` from client and `[F.]` from server).

### Hexadecimal & ASCII Payload Inspection (`-X`)

Finally, I inspected the raw packet bytes in both hexadecimal and ASCII format—the view analysts rely on during forensics or malware traffic analysis when plaintext or embedded signatures are hidden inside payloads:

```bash
sudo tcpdump -nn -r capture.pcap -X
```

For example, the HTTP request packet clearly exposes the cleartext `Host` and `User-Agent` headers right in the ASCII column:

```text
19:15:37.377135 IP 172.17.0.2.60676 > 192.179.26.113.80: Flags [P.], seq 1:86, ack 1, win 511, options [nop,nop,TS val 3655670445 ecr 2449255252], length 85: HTTP: GET / HTTP/1.1
        0x0000:  4500 0089 0757 4000 4006 abe0 ac11 0002  E....W@.@.......
        0x0010:  c0b3 1a71 ed04 0050 9cd1 66b4 0c37 2c6e  ...q...P..f..7,n
        0x0020:  8018 01ff 87b3 0000 0101 080a d9e5 1aad  ................
        0x0030:  91fc ab54 4745 5420 2f20 4854 5450 2f31  ...TGET./.HTTP/1
        0x0040:  2e31 0d0a 486f 7374 3a20 6f70 656e 736f  .1..Host:.openso
        0x0050:  7572 6365 2e67 6f6f 676c 652e 636f 6d0d  urce.google.com.
        0x0060:  0a55 7365 722d 4167 656e 743a 2063 7572  .User-Agent:.cur
        0x0070:  6c2f 372e 3838 2e31 0d0a 4163 6365 7074  l/7.88.1..Accept
        0x0080:  3a20 2a2f 2a0d 0a0d 0a                   :.*/*....
```

<details>
<summary>View complete 9-packet hexadecimal and ASCII output</summary>

```text
reading from file capture.pcap, link-type EN10MB (Ethernet), snapshot length 262144
19:15:37.376330 IP 172.17.0.2.60676 > 192.179.26.113.80: Flags [S], seq 2630969011, win 65320, options [mss 1420,sackOK,TS val 3655670444 ecr 0,nop,wscale 7], length 0
        0x0000:  4500 003c 0755 4000 4006 ac2f ac11 0002  E..<.U@.@../....
        0x0010:  c0b3 1a71 ed04 0050 9cd1 66b3 0000 0000  ...q...P..f.....
        0x0020:  a002 ff28 8766 0000 0204 058c 0402 080a  ...(.f..........
        0x0030:  d9e5 1aac 0000 0000 0103 0307            ............
19:15:37.376987 IP 192.179.26.113.80 > 172.17.0.2.60676: Flags [S.], seq 204942445, ack 2630969012, win 65535, options [mss 1420,sackOK,TS val 2449255252 ecr 3655670444,nop,wscale 8], length 0
        0x0000:  4500 003c 0000 4000 7e06 7584 c0b3 1a71  E..<..@.~.u....q
        0x0010:  ac11 0002 0050 ed04 0c37 2c6d 9cd1 66b4  .....P...7,m..f.
        0x0020:  a012 ffff 657d 0000 0204 058c 0402 080a  ....e}..........
        0x0030:  91fc ab54 d9e5 1aac 0103 0308            ...T........
19:15:37.377018 IP 172.17.0.2.60676 > 192.179.26.113.80: Flags [.], ack 1, win 511, options [nop,nop,TS val 3655670445 ecr 2449255252], length 0
        0x0000:  4500 0034 0756 4000 4006 ac36 ac11 0002  E..4.V@.@..6....
        0x0010:  c0b3 1a71 ed04 0050 9cd1 66b4 0c37 2c6e  ...q...P..f..7,n
        0x0020:  8010 01ff 875e 0000 0101 080a d9e5 1aad  .....^..........
        0x0030:  91fc ab54                                ...T
19:15:37.377135 IP 172.17.0.2.60676 > 192.179.26.113.80: Flags [P.], seq 1:86, ack 1, win 511, options [nop,nop,TS val 3655670445 ecr 2449255252], length 85: HTTP: GET / HTTP/1.1
        0x0000:  4500 0089 0757 4000 4006 abe0 ac11 0002  E....W@.@.......
        0x0010:  c0b3 1a71 ed04 0050 9cd1 66b4 0c37 2c6e  ...q...P..f..7,n
        0x0020:  8018 01ff 87b3 0000 0101 080a d9e5 1aad  ................
        0x0030:  91fc ab54 4745 5420 2f20 4854 5450 2f31  ...TGET./.HTTP/1
        0x0040:  2e31 0d0a 486f 7374 3a20 6f70 656e 736f  .1..Host:.openso
        0x0050:  7572 6365 2e67 6f6f 676c 652e 636f 6d0d  urce.google.com.
        0x0060:  0a55 7365 722d 4167 656e 743a 2063 7572  .User-Agent:.cur
        0x0070:  6c2f 372e 3838 2e31 0d0a 4163 6365 7074  l/7.88.1..Accept
        0x0080:  3a20 2a2f 2a0d 0a0d 0a                   :.*/*....
19:15:37.377481 IP 192.179.26.113.80 > 172.17.0.2.60676: Flags [.], ack 86, win 1051, options [nop,nop,TS val 2449255252 ecr 3655670445], length 0
        0x0000:  4500 0034 0000 4000 7e06 758c c0b3 1a71  E..4..@.~.u....q
        0x0010:  ac11 0002 0050 ed04 0c37 2c6e 9cd1 6709  .....P...7,n..g.
        0x0020:  8010 041b 8fb1 0000 0101 080a 91fc ab54  ...............T
        0x0030:  d9e5 1aad                                ....
19:15:37.385053 IP 192.179.26.113.80 > 172.17.0.2.60676: Flags [P.], seq 1:539, ack 86, win 1051, options [nop,nop,TS val 2449255260 ecr 3655670445], length 538: HTTP: HTTP/1.1 301 Moved Permanently
        0x0000:  4500 024e 0000 4000 7e06 7372 c0b3 1a71  E..N..@.~.sr...q
        0x0010:  ac11 0002 0050 ed04 0c37 2c6e 9cd1 6709  .....P...7,n..g.
        0x0020:  8018 041b 54ba 0000 0101 080a 91fc ab5c  ....T..........\
        0x0030:  d9e5 1aad 4854 5450 2f31 2e31 2033 3031  ....HTTP/1.1.301
        0x0040:  204d 6f76 6564 2050 6572 6d61 6e65 6e74  .Moved.Permanent
        0x0050:  6c79 0d0a 4c6f 6361 7469 6f6e 3a20 6874  ly..Location:.ht
        0x0060:  7470 733a 2f2f 6f70 656e 736f 7572 6365  tps://opensource
        0x0070:  2e67 6f6f 676c 652f 0d0a 436f 6e74 656e  .google/..Conten
        0x0080:  742d 5479 7065 3a20 7465 7874 2f68 746d  t-Type:.text/htm
        0x0090:  6c3b 2063 6861 7273 6574 3d55 5446 2d38  l;.charset=UTF-8
        0x00a0:  0d0a 582d 436f 6e74 656e 742d 5479 7065  ..X-Content-Type
        0x00b0:  2d4f 7074 696f 6e73 3a20 6e6f 736e 6966  -Options:.nosnif
        0x00c0:  660d 0a44 6174 653a 2054 7565 2c20 3239  f..Date:.Tue,.29
        0x00d0:  2044 6563 2032 3032 3620 3139 3a31 353a  .Dec.2026.19:15:
        0x00e0:  3337 2047 4d54 0d0a 4578 7069 7265 733a  37.GMT..Expires:
        0x00f0:  2054 7565 2c20 3239 2044 6563 2032 3032  .Tue,.29.Dec.202
        0x0100:  3620 3139 3a34 353a 3337 2047 4d54 0d0a  6.19:45:37.GMT..
        0x0110:  4361 6368 652d 436f 6e74 726f 6c3a 2070  Cache-Control:.p
        0x0120:  7562 6c69 632c 206d 6178 2d61 6765 3d31  ublic,.max-age=1
        0x0130:  3830 300d 0a53 6572 7665 723a 2073 6666  800..Server:.sff
        0x0140:  650d 0a43 6f6e 7465 6e74 2d4c 656e 6774  e..Content-Lengt
        0x0150:  683a 2032 3233 0d0a 582d 5853 532d 5072  h:.223..X-XSS-Pr
        0x0160:  6f74 6563 7469 6f6e 3a20 300d 0a0d 0a3c  otection:.0....<
        0x0170:  4854 4d4c 3e3c 4845 4144 3e3c 6d65 7461  HTML><HEAD><meta
        0x0180:  2068 7474 702d 6571 7569 763d 2263 6f6e  .http-equiv="con
        0x0190:  7465 6e74 2d74 7970 6522 2063 6f6e 7465  tent-type".conte
        0x01a0:  6e74 3d22 7465 7874 2f68 746d 6c3b 6368  nt="text/html;ch
        0x01b0:  6172 7365 743d 7574 662d 3822 3e0a 3c54  arset=utf-8">.<T
        0x01c0:  4954 4c45 3e33 3031 204d 6f76 6564 3c2f  ITLE>301.Moved</
        0x01d0:  5449 544c 453e 3c2f 4845 4144 3e3c 424f  TITLE></HEAD><BO
        0x01e0:  4459 3e0a 3c48 313e 3330 3120 4d6f 7665  DY>.<H1>301.Move
        0x01f0:  643c 2f48 313e 0a54 6865 2064 6f63 756d  d</H1>.The.docum
        0x0200:  656e 7420 6861 7320 6d6f 7665 640a 3c41  ent.has.moved.<A
        0x0210:  2048 5245 463d 2268 7474 7073 3a2f 2f6f  .HREF="https://o
        0x0220:  7065 6e73 6f75 7263 652e 676f 6f67 6c65  pensource.google
        0x0230:  2f22 3e68 6572 653c 2f41 3e2e 0d0a 3c2f  /">here</A>...</
        0x0240:  424f 4459 3e3c 2f48 544d 4c3e 0d0a       BODY></HTML>..
19:15:37.385088 IP 172.17.0.2.60676 > 192.179.26.113.80: Flags [.], ack 539, win 507, options [nop,nop,TS val 3655670453 ecr 2449255260], length 0
        0x0000:  4500 0034 0758 4000 4006 ac34 ac11 0002  E..4.X@.@..4....
        0x0010:  c0b3 1a71 ed04 0050 9cd1 6709 0c37 2e88  ...q...P..g..7..
        0x0020:  8010 01fb 875e 0000 0101 080a d9e5 1ab5  .....^..........
        0x0030:  91fc ab5c                                ...\
19:15:37.385435 IP 172.17.0.2.60676 > 192.179.26.113.80: Flags [F.], seq 86, ack 539, win 507, options [nop,nop,TS val 3655670453 ecr 2449255260], length 0
        0x0000:  4500 0034 0759 4000 4006 ac33 ac11 0002  E..4.Y@.@..3....
        0x0010:  c0b3 1a71 ed04 0050 9cd1 6709 0c37 2e88  ...q...P..g..7..
        0x0020:  8011 01fb 875e 0000 0101 080a d9e5 1ab5  .....^..........
        0x0030:  91fc ab5c                                ...\
19:15:37.385741 IP 192.179.26.113.80 > 172.17.0.2.60676: Flags [F.], seq 539, ack 87, win 1051, options [nop,nop,TS val 2449255260 ecr 3655670453], length 0
        0x0000:  4500 0034 0000 4000 7e06 758c c0b3 1a71  E..4..@.~.u....q
        0x0010:  ac11 0002 0050 ed04 0c37 2e88 9cd1 670a  .....P...7....g.
        0x0020:  8011 041b 8d85 0000 0101 080a 91fc ab5c  ...............\
        0x0030:  d9e5 1ab5                                ....
```

</details>

---

## Summary of `tcpdump` Options Used

| Flag / Option | Purpose |
| :--- | :--- |
| `-D` | List all available network interfaces for packet capture |
| `-i eth0` | Specify the network interface to monitor (`-i any` captures across all interfaces) |
| `-v` | Print verbose IP/TCP header details (TTL, ID, flags, protocol, length) |
| `-c<N>` | Stop capturing automatically after `N` packets |
| `-nn` | Disable DNS hostname and port-name lookups (faster and avoids alerting threat actors) |
| `port 80` | Capture filter restricting output to HTTP port 80 traffic |
| `-w capture.pcap` | Write raw captured packets to a `.pcap` file for offline analysis |
| `-r capture.pcap` | Read packets back from a saved `.pcap` file |
| `-X` | Display packet payloads in both hexadecimal and ASCII format |

## Key Takeaway

Using `tcpdump` directly from a Linux shell makes it straightforward to identify active interfaces, capture filtered traffic quietly with `-nn` into a `.pcap` file, and dissect both protocol headers (`-v`) and raw hex/ASCII payloads (`-X`) without needing a graphical interface.