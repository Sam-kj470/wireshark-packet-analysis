
# Wireshark Packet Analysis

Network traffic capture and protocol analysis using Wireshark.

## Overview

In this project I captured live network traffic and analyzed it in Wireshark. I used display filters and conversation statistics to track traffic across two network interfaces (Ethernet0 and Ethernet1), look at packet structure, follow DNS lookups and check how transport-layer connections behaved.

During the analysis I found an FTP login attempt sent in cleartext, which I documented along with recommendations to fix it.

## Goal

- Capture real network traffic and separate useful traffic from background noise
- Identify which protocols were active on the network
- Read packet details to confirm whether applications were communicating successfully and securely
- Find and document any insecure or unusual traffic

## Capture Setup

- Operating system: Windows 10 (64-bit)
- Capture tool: Wireshark 3.4.4 (Dumpcap)
- Interfaces captured: Ethernet0 and Ethernet1

## Repository Contents

- `pcaps/` - The three capture files used in this analysis
- `README.md` - Project overview, filters used and findings

## How to Review the Captures

1. Clone this repository.
2. Install Wireshark 3.4.4 or newer.
3. Open any of the capture files in the `pcaps/` folder.
4. Apply the display filters listed below to follow the same analysis.

## Protocols Identified

Looking through the protocol hierarchy, I found these main types of traffic:

### SSH (Encrypted Remote Sessions)

- A Python client using paramiko 2.7.2 connected to remote servers running OpenSSH 8.3p1 on Ubuntu.
- The packets show the key exchange and cipher negotiation completing successfully.
- Algorithms seen: curve25519-sha256 for key exchange, and chacha20-poly1305 and aes256-gcm for encryption.

### HTTP and DNS (Web Traffic and Name Resolution)

- Normal outbound web traffic with DNS queries resolving domain names to IP addresses.
- Requests went out to public sites and content delivery networks, including google.com, bbc.com and hearstapps.com.

### SSDP (Local Device Discovery)

- Local devices sending Simple Service Discovery Protocol multicast messages (`M-SEARCH * HTTP/1.1`) to 239.255.255.250 on UDP port 1900.
- This is normal background traffic from devices looking for services on the local network.

## Display Filters Used

Show ICMP traffic, plus UDP traffic that does not involve host 10.10.1.55:

```
icmp or (udp and !(host 10.10.1.55))
```

Show SSDP multicast discovery traffic:

```
udp.port == 1900 && ip.dst == 239.255.255.250
```

Show FTP traffic:

```
ftp
```

## Finding: Cleartext FTP Login Attempt

While going through the traffic on the Ethernet1 interface, I found an FTP session between a Windows client and the host 10.10.1.55 on port 21.

FTP on port 21 has no encryption, so everything sent in the session, including login details, can be read by anyone capturing the traffic.

What the capture showed:

1. **Username sent in cleartext:** The client sent `USER test02` to 10.10.1.55.
2. **Unusual password:** The client then sent a long string of random, repeated characters as the password (`PASS testfgfyttrutdhfutg...`). This looks more like junk or test input than a real password.
3. **Login rejected:** The server at 10.10.1.55 refused the login and replied with `530 User cannot log in`.

Even though the login failed, this shows that any valid username and password sent over this FTP service would be exposed in plain text.

## Recommendations

- **Stop using plain FTP:** Disable FTP on port 21 on this network segment and move to encrypted options such as SFTP or FTPS.
- **Limit repeated failed logins:** Configure the server or host firewall to block or slow down clients that cause several `530` login failures in a short period of time.
- **Monitor for cleartext protocols:** Regularly check captures or network logs for protocols that send credentials without encryption, such as FTP, Telnet and plain HTTP logins.

## What I Learned

- How to capture traffic and use display filters to focus on what matters
- How to use the protocol hierarchy and conversation statistics to understand a capture
- What a normal SSH key exchange looks like at the packet level
- How to tell normal background traffic (such as SSDP) apart from traffic worth investigating
- Why cleartext protocols like FTP are a real security risk, even when a login fails

## Note

All traffic was captured in a lab environment. The FTP account shown is a test account and no real credentials are included.
