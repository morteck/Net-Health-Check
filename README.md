Network Health Checker

A lightweight Bash script to monitor your network devices. It pings specified hosts, checks for open ports, and logs the results. Optional Telegram alerts can be configured to receive notifications.


---

Features

Ping devices to verify connectivity

Check specified ports for availability

Generate daily log files with timestamps

Optional Telegram integration for alerts



---

Requirements

bash

ping

nc (Netcat)

curl (only if Telegram alerts are enabled)



---

Installation

git clone https://github.com/yourusername/network-health-checker.git
cd network-health-checker
chmod +x network_health_check.sh


---

Configuration

Edit the script to add your devices and ports:

DEVICES=(
  "192.168.1.1"    # Router
  "192.168.1.10"   # Proxmox server
  "192.168.1.20"   # NAS
)

declare -A PORTS
PORTS["192.168.1.1"]="80 443 22"
PORTS["192.168.1.10"]="8006 22"
PORTS["192.168.1.20"]="22 445"

To enable Telegram alerts, add your token and chat ID:

BOT_TOKEN="your_bot_token_here"
CHAT_ID="your_chat_id_here"


---

Usage

Run the script manually:

./network_health_check.sh

Set up a cron job to run it automatically:

crontab -e
0 8 * * * /path/to/network_health_check.sh

Log files are saved as:

~/network_health_YYYY-MM-DD.log


---

Example Output

Network Health Check - 2025-08-27
Checking 192.168.1.1...
  Ping: Success
  Port 80: OPEN
  Port 443: OPEN
  Port 22: OPEN

Checking 192.168.1.10...
  Ping: FAIL
  Port 8006: CLOSED
  Port 22: CLOSED


---

License:

MIT License. Feel free to use, modify, and share.
