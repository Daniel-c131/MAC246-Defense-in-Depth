# Designing Defense in Depth for a Small Campus Network

## Course Information
- Course: MAC246 - Advanced Network Security
- Institution: LaGuardia Community College, CUNY
- Semester: Fall 2026

## Project Authors
- Daniel Pazmino
- Tsetan Tashi
- Sunil Mohabir
- Jayden Diaz
- Devharsh Trivedi

## Project Overview

This project explores a defense-in-depth security architecture for a small campus network using Cisco Packet Tracer and Kali Linux.

## Implemented Security Controls

- VLAN segmentation
- Router access control lists
- Switch port security
- DHCP snooping
- Stateful nftables firewall
- Firewall logging
- Suricata intrusion detection
- SSH and HTTP access restrictions
- Authenticated SFTP file transfer

## Tools Used

- Cisco Packet Tracer
- Kali Linux
- Nmap
- nftables
- Suricata
- OpenSSH
- Overleaf

## Experimental Results

- Six out of six firewall access decisions matched the intended policy.
- Unauthorized administrative connections were restricted.
- Firewall logging recorded denied traffic.
- Suricata generated four alert records.
- SFTP file integrity was verified using SHA-256.

## Limitations

Dynamic ARP Inspection, multifactor authentication, and backup recovery were not implemented. Port security and DHCP snooping configurations were verified, but attack scenarios were not tested.

## Publication Status

Research paper pending instructor approval. DOI information will be added after approval.
