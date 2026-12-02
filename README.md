## 🏋️ `pve_status_report.sh`: PVE status report with Telegram notification

This script generates a **complete daily report** on the state of your **Proxmox VE (PVE)** host and of all its **VMs (QEMU)** and **CTs (LXC)**. It sends everything directly to your **Telegram group**, nicely formatted.

---

### ✅ Features

- Shows **CPU, RAM, disk** usage and **uptime** of the host
- Lists all **online VMs and CTs** with:
  - Real `% CPU` (through `ps` for QEMU, `cpu.stat` for LXC)
  - RAM used / allocated
  - Uptime in the format `7j18h` or `1h32`
- Lists the **offline** VMs/CTs
- **cgroup v2 compatibility** for LXC
- Sends the report to **Telegram** (bot + group)

---

### 🛠️ Prerequisites

- Proxmox VE with `bash`, `awk`, `curl`
- A **Telegram bot** and the **ID of the group** in which you want to send the reports
- System using **cgroup v2** (case detected automatically)

---

### 📁 Installation

1. Place the script here:
   ```bash
   /home/scripts/pve_status_report.sh
   ```

2. Make it executable:
   ```bash
   chmod +x /home/scripts/pve_status_report.sh
   ```

3. Add it to `crontab` for an automatic execution every morning at 8:00:
   ```bash
   crontab -e
   ```

   And add:
   ```cron
   0 8 * * * /home/scripts/pve_status_report.sh
   ```

---

### ✏️ Configuration

The two following variables must be correctly set at the top of the script:

```bash
TELEGRAM_BOT_TOKEN="TON_TOKEN_ICI"
TELEGRAM_CHAT_ID="TON_CHAT_ID_ICI"
```

---

### 📦 Example of Telegram output

```text
📊 État de PVE [pve] – 2025-04-23 17:10

🔥 Hôte pve
CPU : 2 %
Charge moyenne : 2.69, 2.83, 3.06
RAM : 76.9 % (7932 Mo / 16384 Mo)
Disque : 8 % (32G / 444G)
Uptime : 7j19h

📦 VM & CT :

🟢 En ligne :
🟢 jellyfin 20308096
CPU 1.6%, RAM 3817/8192 Mo, Uptime: 7j03h

🔴 Hors ligne :
🔴 kali 101
CPU 0%, RAM 0/8192 Mo, Uptime: 0h00
```

---

### 🧪 Debug and tips

- If an LXC CPU value is missing or aberrant, the script forces `0%` by default
- You can run this script manually at any time:
  ```bash
  bash /home/scripts/pve_status_report.sh
  ```
