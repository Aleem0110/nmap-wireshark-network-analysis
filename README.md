# nmap-wireshark-network-analysis
Practical project demonstrating network reconnaissance and port scanning using Nmap, with traffic analysis in Wireshark

# Network Port Scanning  

**Date:** 2025-09-22

## Objective
Perform a basic port scan on my local network using Nmap and capture traffic with Wireshark to verify results.

## What I did (steps)
1. Created a project folder on Desktop: `Network_scanning`.  
2. Ran Nmap to scan my local network and saved output to `scan_results.txt`.  
   - Command used (example):
     ```
     nmap -sT 192.168.1.1/24 -oN scan_results.txt
     ```
3. Captured network packets with Wireshark during the scan and saved the capture as `nmap_scan_capture.pcapng`.  
4. Exported a filtered pcap (only relevant packets) as `nmap_filtered_capture.pcapng` (optional, smaller).  
5. Took screenshots of:
   - Terminal output → `screenshots/nmap_output.png`  
   - Wireshark showing SYN / SYN-ACK packets → `screenshots/wireshark_capture.png`

## Commands & tools
- Tools: Nmap (Windows), Wireshark (Windows)  
- Main commands run:

- (use `-sS` if you have raw socket permissions / admin and prefer SYN scan)
- Wireshark: Start capture on the active interface, run the Nmap scan, then Stop → File → Save as `nmap_scan_capture.pcapng`.

## Findings (summary)
- See full output in `scan_results.txt`.  
- Verified scan results with packet captures: SYN packets from scanner and SYN-ACK replies from targets confirm open ports.  
- (Example) `192.168.1.10` — open ports observed: PORT      STATE SERVICE
135/tcp   open  msrpc
139/tcp   open  netbios-ssn
445/tcp   open  microsoft-ds
554/tcp   open  rtsp
2869/tcp  open  icslap
5357/tcp  open  wsdapi
10243/tcp open  unknown
  


## Suggestions / Next steps
- Close or restrict unused services.  
- Use firewall rules to limit access to critical ports.  
- Use strong authentication (SSH keys) and keep services patched.

## Files included in this repository
- `scan_results.txt` — raw Nmap output  
- `Wireshark_capture.pcapng` — full Wireshark capture   
-   README.md` — this file  
- `screenshots/nmap_output.png`  
- `screenshots/wireshark_capture.png`

## Notes
- Scanned only my own local network for learning purposes.
- Do **not** scan or probe networks/devices you do not own or do not have permission to test.

