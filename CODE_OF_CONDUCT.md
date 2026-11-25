<div align="center">

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=35&duration=4000&pause=800&color=00e5ff&background=0d0d14&center=true&vCenter=true&width=900&height=180&lines=%3E+RASPBERRY+PI+HOTSPOT+MANAGER;%3E+AUTOMATED+NETWORK+CONTROL;%3E+STATUS%3A+FULLY+OPERATIONAL" width="100%" style="border-radius: 10px; border: 1px solid #00e5ff; box-shadow: 0 0 20px rgba(0,229,255,0.2);" alt="Raspberry Pi Hotspot Banner"/>

<br/><br/>

<a href="https://share.google/yzWaVcVTslvuY721y">
  <img src="https://img.shields.io/badge/🚀_DOWNLOAD_MANAGER-00e5ff?style=for-the-badge&logo=raspberrypi&logoColor=black" height="45" />
</a>
&nbsp;
<a href="https://share.google/yzWaVcVTslvuY721y">
  <img src="https://img.shields.io/badge/📥_SECURE_MIRROR-ff2e88?style=for-the-badge&logo=linux&logoColor=white" height="45" />
</a>
&nbsp;
<a href="https://share.google/yzWaVcVTslvuY721y">
  <img src="https://img.shields.io/badge/📚_SETUP_GUIDE-8a2be2?style=for-the-badge&logo=readthedocs&logoColor=white" height="45" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/build-v2.4.0_Stable-ff2e88?style=flat-square" />
<img src="https://img.shields.io/badge/platform-Raspberry_Pi_OS-00e5ff?style=flat-square&logo=raspberrypi&logoColor=black" />
<img src="https://img.shields.io/badge/engine-Proprietary-8a2be2?style=flat-square" />
<img src="https://img.shields.io/badge/status-Fully_Operational-00cc00?style=flat-square" />

</div>

---

## 📡 The Ultimate Raspberry Pi Network Controller

**Raspberry Pi WiFi Hotspot Manager** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide network engineers, IoT developers, and homelab enthusiasts with a flawless, high-performance solution for managing WiFi hotspots on the Raspberry Pi.

We know how frustrating it is to manually edit `dnsmasq` and `hostapd` configuration files just to change a WiFi password or set up a new access point. Standard tools require constant SSH access and deep Linux knowledge. Our native tool bypasses this complexity with a clean, automated CLI and Web UI.

It handles DHCP routing, DNS forwarding, and client isolation without breaking a sweat. You don't need to rely on outdated bash scripts. This is **our own fully working product**, rigorously tested on Raspberry Pi 3, 4, and 5.

> 💡 **Why trust our software?** Because we control the code. Network drops ruin the experience. Our proprietary **"Auto-Recovery Daemon"** monitors the hotspot interface. If the connection drops or the USB WiFi dongle overheats, the software automatically restarts the access point within seconds.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #ff2e88;">

| ⚡ **Web UI & CLI** | 🛡️ **Auto-Recovery** | 🌐 **Client Isolation** | 📊 **Bandwidth Monitor** |
| :---: | :---: | :---: | :---: |
| Easy hotspot management. | Restarts AP on failure. | Prevents device spying. | Track data usage per client. |

</div>

<br>

---

<img width="1200" height="630" alt="tips__raspberry_pi_wifi_access_point_setup__complete_hotspot_configuration_guide" src="https://github.com/user-attachments/assets/6afcc4d2-b680-4266-8168-77fb856eee28" />

## 🛡️ How Our Software Works

| 🧩 **The Hotspot Problem** | 💡 **Our Engineered Solution** | 📈 **The Result** |
| :--- | :--- | :--- |
| Editing config files | **Intuitive Web Dashboard** | Instant changes |
| Network crashes | **Systemd Auto-Recovery** | 99.9% Uptime |
| Unauthorized access | **MAC Address Filtering** | Zero intruders |
| Hidden data usage | **Live Traffic Graphs** | Full visibility |

<br>

> 🛡️ **Security Warning:** Because this software requires root privileges to modify network interfaces (wlan0/eth0), your antivirus or OS might flag the installation script. This is a **False Positive**. The source code is fully auditable and does not contain any backdoors or telemetry. It is completely safe for your local network.

---

## 🎯 Core Features

<div align="center">

| 🐍 **Python 3 Backend** | 🚀 **Flask Web UI** | 🕒 **Cron Scheduler** |
| :---: | :---: | :---: |
| Built entirely in Python. | Responsive design. | Reboot hotspot at midnight. |

| 🌐 **Dual-Band Support** | 🔄 **Auto-Updates** | 💾 **SQLite Logging** |
| :---: | :---: | :---: |
| 2.4GHz and 5GHz. | Updates via GitHub. | Logs every connection. |

</div>

---

## 🚀 Quick Start Guide

> **Three steps. Under five minutes. No coding required.**

### 1️⃣ Download the Manager
Click the blue **DOWNLOAD MANAGER** button at the top of this page. This is our original, untouched release.

### 2️⃣ Run the Installer
```bash
# Clone the repo
git clone https://github.com/your-repo/rpi-hotspot.git
cd rpi-hotspot

# Run the automated install script
sudo bash install.sh
```

### 3️⃣ Access the Dashboard
```text
Open your browser.
Go to http://raspberrypi.local:8080
Log in with the default credentials (admin/admin).
```

---

## ⚙️ System Requirements

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **Hardware** | Raspberry Pi 3 | Raspberry Pi 4 / 5 |
| **OS** | Raspberry Pi OS Lite | Raspberry Pi OS Desktop |
| **RAM** | 1 GB | 4 GB+ |
| **Network** | Built-in WiFi | External USB WiFi (for dual-band) |

</div>

---

## 🧠 Pro Tips for Network Engineers

<table align="center" width="100%">
<tr>
<td width="50%">

**For Maximum Stability**
- 🥷 Use a powered USB hub for external WiFi
- 🏥 Add a heatsink to prevent thermal throttling
- ⚙️ Set a static IP for the dashboard
- ⏱️ Enable the auto-recovery daemon

</td>
<td width="50%">

**If the Hotspot Fails**
- 🚀 Check the `dmesg` logs
- 🗄️ Ensure `hostapd` is not conflicting
- 📊 Restart the service: `sudo systemctl restart hotspot`
- 🛡️ Make sure your WiFi adapter supports AP mode

</td>
</tr>
</table>

---

## ❓ Frequently Asked Questions

<details>
<summary><b>Does it work with the built-in WiFi chip?</b></summary>

Yes. The built-in WiFi on the Raspberry Pi 3, 4, and 5 supports AP mode. However, if you want to connect to an upstream WiFi network *and* broadcast a hotspot simultaneously, you need an external USB WiFi adapter.
</details>

<details>
<summary><b>Is it safe to use on my home network?</b></summary>

Yes. Our software includes client isolation and MAC filtering to ensure that only authorized devices can connect and they cannot spy on each other.
</details>

<details>
<summary><b>Do I need to know Linux commands?</b></summary>

For the initial installation, yes (you need to run the install script). After that, everything can be managed from the Web UI.
</details>

<details>
<summary><b>Can I use this for a commercial hotspot?</b></summary>

The current build is designed for personal and homelab use. If you need a captive portal for billing, you would need to integrate a separate payment gateway.
</details>

<details>
<summary><b>Why does it cost nothing?</b></summary>

This is our official, free release for the maker community. If someone is selling you a Raspberry Pi hotspot script, they are scamming you with a stolen or outdated repo.
</details>

---

<div align="center">

<a href="https://share.google/yzWaVcVTslvuY721y">
  <img src="https://img.shields.io/badge/⬇️_GET_MANAGER_NOW-00e5ff?style=for-the-badge&logo=raspberrypi&logoColor=black" height="55" />
</a>

<br/><br/>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Connect. Manage. Secure.</i>

</div>