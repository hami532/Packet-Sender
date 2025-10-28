With this source, you can test your server and send completely real packets to your site's URL or server's IP.
Hami Security — Advanced Packet Sender (CLI)
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Short description:
This Python script is a packet-generation tool intended for authorized security testing and research in controlled environments. It supports creating ICMP, TCP, and UDP packets, optional payloads (text or hex), and a flood mode for stress-testing under permitted conditions. The script includes source IP spoofing options and configurable delay between packets for flexible test scenarios
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
High-level features: 
Interactive CLI for selecting target, packet type (ICMP/TCP/UDP), destination port, payload, and count.
Flood mode (infinite) for stress testing in isolated labs.
Optional source IP spoofing or randomization.
Uses Scapy for packet crafting and sending; minimal external UX through Colorama.
Graceful stop on Ctrl+C with statistics.
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
How it works — high level (not operational steps):
At a high level the script resolves the target to an IP address, builds an IP packet for the selected protocol, optionally inserts a payload, assigns a source IP (local, provided, or random), and transmits packets via Scapy’s send routine. When configured for finite count it stops after sending the requested number; in flood mode it runs until interrupted
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Dependencies:
1-Python 3.x
2-Scapy (packet crafting/sending)
3-Colorama (console color output)
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Usage guidance (non-actionable):
This script is provided for educational and authorized security-testing purposes only. Use it to learn about packet structures, simulate traffic in isolated labs, or verify defensive measurements in controlled setups. Always get written permission before running tests against any systems you do not own
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Security & Legal Notice🔐:
1-This code can be misused to perform denial-of-service or evasion techniques. Misuse may violate laws and cause harm.
2-The author and repository owner disclaim responsibility for any illegal or unethical use.
3-Always follow a responsible disclosure policy and legal/organizational rules when testing.
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
How it runs — Execution flow:
1-pip install scapy colorama
2-python3 Sender-CLI-EN.py
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
