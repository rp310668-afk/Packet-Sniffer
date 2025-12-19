# Packet-Sniffer
 from scapy.all import*
• def packet_callback(packet):
• if packet.haslayer(IP):
• print(packet[IP].src, '->', packet[IP].dst)
• sniff(pm-packet_callback, count=5)
