# tool-s-
tool-s

A network and recon toolkit for Termux with a clean terminal menu.

  _____ ___   ___  _          ____
 |_   _/ _ \ / _ \| |        / ___|
   | || | | | | | | |  ____  \___ \
   | || |_| | |_| | |_|____|  ___) |
   |_| \___/ \___/|____|     |____/

Features

#	Tool	What it does
1	Nmap Scanner	Quick, service, full-port, aggressive or custom scans
2	IP Tracer	Location, ISP and timezone for an IP
3	Whois Lookup	Domain and IP registration info
4	DNS Lookup	A, AAAA, MX, NS and TXT records
5	Ping & Traceroute	Check reachability and the route to a host
6	HTTP Headers	View a website's response headers
7	My Network Info	Your public and local IP
8	RED HAWK	Website recon framework (auto-installed)
9	View Logs	Scan results are saved automatically

Missing packages are installed automatically the first time you use a tool.

Install

pkg install git -y
git clone https://github.com/YOUR_USERNAME/tool-s.git
cd tool-s
bash install.sh

Usage

tool-s

Results are saved to ~/tool-s-logs.

Disclaimer

This project is for education and authorized security testing only.
Only scan systems you own or have written permission to test.
The author is not responsible for misuse.

License

MIT
