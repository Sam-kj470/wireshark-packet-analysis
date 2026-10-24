# wireshark-packet-analysis
Network traffic analysis and protocol investigation using Wireshark.
# Wireshark Packet Analysis Project

## 📝 What this Project Does
This project demonstrates the collection, protocol inspection, and structural analysis of live network traffic using **Wireshark**. By applying targeted display filters and evaluating conversation statistics, I tracked communications across local network interfaces (`Ethernet0` and `Ethernet1`) to evaluate packet structures, domain name resolutions, and transport-layer behaviors.

## 💡 Why it is Useful
Understanding how raw network packets interact is the foundation of network administration, troubleshooting, and basic system audits. This project highlights my practical ability to use Wireshark to cut through background network noise, isolate specific protocols, and read structural packet frames to confirm whether applications are communicating successfully and securely.

## 🚀 How to Get Started
To review the data and logs explored in this packet analysis:
1. Clone this repository to your local computer.
2. Ensure you have **Wireshark (v3.4.4 or newer)** installed.
3. Open the capture logs located in the `/pcaps` directory to review the live packet sequences.

---

## 🔍 Network Capture Context & Protocol Dissection

### 🖥️ Captured System Specifications
- **Operating System:** 64-bit Windows 10 (Build 19042)
- **Host Hardware Profile:** Intel(R) Core(TM) i5-3570 CPU @ 3.40GHz
- **Capture Engine:** Dumpcap via Wireshark 3.4.4

### 📦 Mapped Protocol Hierarchies

A complete filter pass of the capture logs revealed the following network layers in active operation:

1. **Encrypted Remote Sessions (SSH-2.0):** Python-based `paramiko_2.7.2` clients establishing connections with remote servers running `OpenSSH_8.3p1 Ubuntu`. The packets log the successful negotiation of keys and ciphers (`curve25519-sha256`, `chacha20-poly1305`, and `aes256-gcm`).
2. **Web Content & Domain Routing (HTTP / DNS):** Standard outbound traffic resolving addresses through Top-Level Domain registries. The capture maps local requests out to global delivery networks, including `://google.com`, `://bbc.com`, and `://hearstapps.com`.
3. **Local Hardware Configuration (SSDP):** Local devices using the Simple Service Discovery Protocol to broadcast multicast discovery messages (`M-SEARCH * HTTP/1.1`) over `239.255.255.250:1900`.

---

## 🎛️ Applied Display Filters

The following display filters were utilized to isolate and investigate specific traffic segments:

```bash
# Isolate ICMP diagnostic packets while filtering out noise from the suspicious target host
icmp or (udp and !(host 10.10.1.55))
```

```bash
# Target local multicast service discovery loops on the default SSDP port
udp.port == 1900 && ip.dst == 239.255.255.250
```

---

## 🚨 Detailed Analysis of Traffic Anomalies

During the analysis of traffic frames on the secondary interface link (`Ethernet1`), an insecure application layer exchange was documented.

### Incident Tracking: Cleartext FTP Authentication Breakdown
The capture files recorded an interactive File Transfer Protocol (FTP) transaction involving the host `DESKTOP-HCEJVJ5` and the target machine `10.10.1.55` on standard unencrypted port 21. Because the session lacks a TLS cryptographic wrapper, all text variables passed through the stream were completely exposed to the wire:

1. **User Identity Flag:** The client broadcast a plaintext user verification instruction to `10.10.1.55`: `USER test02`.
2. **Abnormal Password Input:** The client immediately followed up by passing an unusually long, repetitive character padding string as a password credential: `PASS testfgfyttrutdhfutghooohhfhhf...`.
3. **Server Rejection:** The destination application at `10.10.1.55` flags the anomalous parameters and completely blocks access to the account, returning a `530 User cannot log in.` server error status.

### Recommended System Improvements
- **Enforce Encrypted Transfers:** Deprecate the use of plaintext port 21 FTP across the network segment. Update assets to require encrypted alternatives such as SFTP or FTPS.
- **Implement Application Rate-Limiting:** Configure the host access controls to block connection sockets that trigger consecutive `530` login failure statuses within a tight timeframe.

---

## 🤝 Maintainers
This repository is managed independently as a networking and packet analysis homelab project. Feel free to open an issue or drop a suggestion in the repository tracking tab if you have questions about the data filters used!
