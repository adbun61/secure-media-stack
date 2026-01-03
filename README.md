# Secure Containerised Media Automation Stack with VPN Gateway & Leak Protection

## 📌 Project Overview

This project deploys a **containerised media automation stack** using Docker, routed through a **VPN gateway (Gluetun + Private Internet Access)** to enforce secure outbound traffic and prevent IP/DNS leaks.
The stack integrates:

* **Prowlarr** → Indexer aggregation & sync
* **qBittorrent & NZBGet** → Downloader services
* **Gluetun** → VPN gateway with kill-switch & firewall
* **Host-mapped storage** → Persistent downloads via `/data`
* **LAN-only service exposure** → Accessible from local devices only

The system ensures **no torrent or Usenet traffic can exit without the VPN tunnel**, while keeping web UIs accessible on the local network.

---

## 🧠 Key Achievements

✔ Forced all downloader containers through a single **VPN gateway**
✔ Solved **Docker subnet collision** preventing network recreation
✔ Correctly injected **PIA OpenVPN credentials** into Gluetun
✔ Enabled **PIA port forwarding** and bound qBittorrent to `tun0`
✔ Validated configuration using **torrent swarm IP leak detection**
✔ Maintained **LAN access** without exposing services to the internet

---

## 🏗 Architecture

```
Internet
   ↓
Private Internet Access (OpenVPN)
   ↓
Gluetun VPN Gateway (Firewall + Kill-Switch)
   ↓
┌──── Docker Bridge (LAN-only network) ─────┐
│ Prowlarr → Radarr                         │
│      ↓          ↓                          │
│  qBittorrent / NZBGet → /data (host)       │
└────────────────────────────────────────────┘
```

---

## 🛠 Skills Demonstrated

### 🐳 **Containerisation & Orchestration**

* Docker
* Docker Compose
* Capability & device binding (`NET_ADMIN`, `/dev/net/tun`)
* Service dependency health conditions
* Secrets via environment variables and `.env`

### 🌐 **Networking**

* Subnet planning and collision resolution
* Gateway routing via VPN interfaces (`tun0`)
* Internal container name resolution
* Port mapping for LAN access
* DNS forwarding

### 🔒 **Security & Privacy**

* VPN-enforced network gateway
* Firewall kill-switch behaviour
* Interface binding to prevent leaks
* IP leak validation using live swarm detection
* Isolation of services to LAN-only

### 🧪 **Testing & Reliability**

* Docker healthchecks
* Log inspection (`docker logs`, `docker exec curl`)
* Connectivity validation
* Peer/swarm IP verification

### 🧠 **System Troubleshooting**

* Reading structured error logs
* Diagnosing misconfigured VPN regions
* Debugging network isolation issues
* Iterative config correction
* Validating assumptions with real tests

---

## 📁 Storage Mapping

All downloader containers map internal `/data` to host:

```
/data → /data on host laptop
```

Suggested folder structure used by download clients:

```
/data
 ├── torrents/
 ├── usenet/
```

---

## 🚀 Post-Deployment Optimisations

* Bound torrent traffic to `tun0`
* Injected forwarded port from VPN into qBittorrent
* Enabled DHT, PeX, and LSD for better peer discovery
* Selected PIA regions that support port forwarding (e.g. Netherlands, Switzerland, Canada)

---

## 🔍 Validation Method

A torrent swarm IP-leak magnet test was used to confirm:

* qBittorrent traffic exits via **PIA VPN IP**
* **Home ISP IP is never exposed**
* Country and ASN match **PIA network allocation**

---

## ⭐ Portfolio Value

This project is suitable for showcasing:

* Systems engineering
* Container deployment
* Network security
* VPN routing enforcement
* Real troubleshooting ability
* Service automation and validation

---

## 👤 Author

**Built and documented by:** *A systems-focused developer demonstrating secure networking and container orchestration skills.*

---

## 🏁 Final Result

A secure, automated, leak-proof media stack that:

* **Only works when the VPN tunnel is up**
* **Imports downloads into Radarr automatically**
* **Exposes web UIs only on the local network**
* **Maintains privacy and host isolation**
* **Implements a practical kill-switch and routing hard-lock**

---

## Future Improvements (optional ideas)

* Add Sonarr with Prowlarr sync
* Automate port-forward injection into qBittorrent via compose
* Integrate Tailscale for encrypted remote access
* Snapshot `/data` for backups
* Add monitoring dashboard (Grafana/Prometheus)
