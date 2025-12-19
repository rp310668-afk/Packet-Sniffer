# Packet-Sniffer
My project is based on the malicious packet detector.
Network Packet Sniffmg Project
Python using Scapy
Complete Project Presentation
Introduction
• Packet sniffmg is the process of capturing and
analyzing network packets.
• This project demonstrates packet sniffing using
Python and Scapy.
Objective
• • Capture live network packets
• • Display source and destination IP addresses
• • Understand real-time network communication
Tools & Technologies
• • Python
• • Scapy Library
• • Kali Linux / Windows
• • Wireshark ( optional)
Theory
• Scapy is a powerful Python-based interactive
packet manipulation tool.
• It can sniff, decode, and analyze network
packets easily.
Source Code
• from scapy .. all import *
• def packet_callback(packet):
• if packet.haslayer(IP):
• print(packet[IP].src, '->', packet[IP].dst)
• sniff(pm=packet_callback, count=5)
Network Packet Sniffing Project
Python using Scapy Library
