# WiFi Power 🔐

> Advanced WPA/WPA2/WPA3 Security Assessment Desktop Application

**WiFi Power** is a professional desktop application for wireless network security assessment, penetration testing, and educational purposes. Built with Python FastAPI backend and React + Electron frontend.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.10+-blue.svg)
![Node](https://img.shields.io/badge/node-18+-green.svg)
![Electron](https://img.shields.io/badge/electron-28+-purple.svg)

---

## ⚠️ LEGAL DISCLAIMER

**FOR AUTHORIZED EDUCATIONAL USE ONLY**

This tool is designed for:
- Security professionals conducting authorized penetration tests
- Network administrators testing their own networks
- Educational and research purposes in controlled environments

**YOU MUST HAVE EXPLICIT PERMISSION** to test any wireless network. Unauthorized access to computer networks is illegal and punishable by law.

The developers assume NO LIABILITY and are NOT RESPONSIBLE for any misuse or damage caused by this program.

---

## ✨ Features

### Core Functionality
- 🔍 **Network Discovery** - Scan for WiFi networks with detailed information
- 🎯 **Multiple Attack Vectors**
  - WPA/WPA2 Handshake Capture
  - PMKID Attack (clientless)
  - WPS PIN Brute Force
  - Evil Twin Simulation
- 💪 **Advanced Cracking**
  - GPU-accelerated password cracking (CUDA/OpenCL)
  - Multiple attack modes (dictionary, rules, brute-force, hybrid, mask)
  - Custom wordlist generation
- 📊 **Professional Reporting**
  - PDF report generation
  - Export to JSON, CSV, HTML
  - Security analysis and recommendations

### Application Features
- 🖥️ **Modern Desktop UI** - Beautiful, intuitive interface
- 📈 **Real-time Dashboard** - Live statistics and monitoring
- ⏰ **Task Scheduler** - Automated scans and attacks
- 💾 **Database Integration** - Complete scan/attack history
- 🔔 **Notifications** - Email and desktop alerts
- 🌙 **Dark Mode** - Eye-friendly interface
- 🔌 **REST API** - Full API for automation and integration

---

## 📋 Requirements

### System Requirements
- **OS**: Linux (Kali, Ubuntu 20.04+, Debian, Parrot)
- **RAM**: 4GB minimum, 8GB recommended
- **GPU**: Optional (NVIDIA/AMD for faster cracking)
- **WiFi Adapter**: Monitor mode capable adapter

### Software Dependencies

**Backend:**
- Python 3.10+
- aircrack-ng suite
- hashcat
- hcxdumptool & hcxpcaptool (optional)
- reaver & bully (optional)

**Frontend:**
- Node.js 18+
- npm or yarn

---

## 🚀 Installation

### Quick Install (Recommended)

```bash
# Clone repository
git clone https://github.com/yourusername/wifi-power.git
cd wifi-power

# Run installation script
chmod +x scripts/install.sh
sudo ./scripts/install.sh
```

### Manual Installation

#### 1. Install System Dependencies

**Kali Linux / Debian / Ubuntu:**
```bash
sudo apt update
sudo apt install -y \
    aircrack-ng \
    hashcat \
    hcxdumptool \
    hcxtools \
    reaver \
    bully \
    hostapd \
    dnsmasq \
    python3.10 \
    python3-pip \
    sqlite3
```

#### 2. Install Backend Dependencies

```bash
cd backend
pip install -r requirements.txt
```

#### 3. Install Frontend Dependencies

```bash
cd frontend
npm install
```

#### 4. Initialize Database

```bash
cd backend
python -m alembic upgrade head
```

---

## 🎮 Usage

### Development Mode

**Terminal 1 - Start Backend:**
```bash
cd backend
python main.py
# API runs on http://localhost:8000
```

**Terminal 2 - Start Frontend:**
```bash
cd frontend
npm run dev
# Electron app launches automatically
```

### Production Build

```bash
# Build full application
npm run build:all

# Packaged app will be in dist/
# - wifi-power-1.0.0.AppImage (Linux)
# - wifi-power-1.0.0.exe (Windows)
# - WiFi Power.app (macOS)
```

### Using the Application

1. **Launch WiFi Power** (requires root/sudo)
   ```bash
   sudo ./wifi-power
   ```

2. **Select WiFi Interface** - Choose your monitor-capable adapter

3. **Scan Networks** - Discover available WiFi networks

4. **Select Target** - Choose a network to assess

5. **Choose Attack Vector**:
   - Handshake Capture (most common)
   - PMKID Attack (no client needed)
   - WPS Attack (if WPS enabled)

6. **Start Attack** - Monitor progress in real-time

7. **Crack Password** - Use integrated hashcat with custom wordlists

8. **Generate Report** - Export findings to PDF/JSON

---

## 🏗️ Architecture

```
wifi-power/
├── backend/           # FastAPI Python backend
│   ├── api/          # REST API routes
│   ├── core/         # Core logic (bash wrapper)
│   ├── database/     # SQLAlchemy models
│   ├── services/     # Business logic
│   └── main.py       # Entry point
├── frontend/         # React + Electron frontend
│   ├── src/
│   │   ├── components/  # Reusable UI components
│   │   ├── pages/       # Application pages
│   │   └── services/    # API client
│   └── electron/        # Electron main process
├── shared/           # Shared resources
│   ├── wordlists/   # Password lists
│   └── templates/   # Report templates
└── tests/            # Automated tests
```

### Tech Stack

**Backend:**
- FastAPI - Modern Python web framework
- SQLAlchemy - ORM for database
- APScheduler - Task scheduling
- WebSockets - Real-time updates
- ReportLab - PDF generation

**Frontend:**
- React 18 + TypeScript - UI framework
- Electron - Desktop wrapper
- TailwindCSS - Styling
- Recharts - Data visualization
- TanStack Query - Data fetching
- Zustand - State management

**Database:**
- SQLite - Embedded database

---

## 📖 API Documentation

Once the backend is running, visit:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc

### Quick API Examples

**Start a network scan:**
```bash
curl -X POST http://localhost:8000/api/scans \
  -H "Content-Type: application/json" \
  -d '{"interface": "wlan0", "duration": 60}'
```

**Get scan results:**
```bash
curl http://localhost:8000/api/scans/1/results
```

**Launch handshake attack:**
```bash
curl -X POST http://localhost:8000/api/attacks \
  -H "Content-Type: application/json" \
  -d '{
    "target_bssid": "AA:BB:CC:DD:EE:FF",
    "attack_type": "handshake",
    "channel": 6
  }'
```

---

## 🗓️ Scheduler

Create automated scans that run on schedule:

```python
# Example: Daily scan at 2 AM
{
  "name": "Daily Security Scan",
  "schedule": "0 2 * * *",  # Cron format
  "config": {
    "interface": "wlan0",
    "scan_duration": 300,
    "auto_report": true
  }
}
```

---

## 📊 Reports

Generate professional security assessment reports:

- **PDF Reports** - Formatted, printable reports
- **JSON Export** - Machine-readable data
- **CSV Export** - Spreadsheet-compatible
- **HTML Reports** - Interactive web reports

Report includes:
- Executive summary
- Network vulnerability analysis
- Encryption strength assessment
- Attack vector details
- Security recommendations
- Remediation steps

---

## 🔧 Configuration

Edit `backend/config.yaml`:

```yaml
app:
  name: "WiFi Power"
  version: "1.0.0"
  debug: false

database:
  url: "sqlite:///wifi_power.db"

hashcat:
  workload: 3  # 1-4, higher = faster but more resource intensive
  gpu: true
  rules: "/usr/share/hashcat/rules/best64.rule"

wordlists:
  default: "/usr/share/wordlists/rockyou.txt"
  custom_dir: "./shared/wordlists"

notifications:
  email:
    enabled: true
    smtp_server: "smtp.gmail.com"
    smtp_port: 587
  desktop:
    enabled: true

scheduler:
  enabled: true
  timezone: "UTC"
```

---

## 🧪 Testing

```bash
# Backend tests
cd backend
pytest

# Frontend tests
cd frontend
npm test

# E2E tests
npm run test:e2e
```

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [aircrack-ng](https://aircrack-ng.org/) - WiFi security auditing
- [hashcat](https://hashcat.net/) - Advanced password recovery
- [hcxtools](https://github.com/ZerBea/hcxtools) - PMKID attack tools
- [FastAPI](https://fastapi.tiangolo.com/) - Modern Python web framework
- [React](https://react.dev/) - UI framework
- [Electron](https://www.electronjs.org/) - Desktop framework

---

## 📧 Contact

- **Issues**: [GitHub Issues](https://github.com/yourusername/wifi-power/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/wifi-power/discussions)
- **Security**: security@wifipower.com

---

## ⚖️ Ethical Use

This tool is intended for:
✅ Authorized penetration testing
✅ Educational purposes
✅ Security research
✅ Testing your own networks

❌ NOT for:
- Unauthorized network access
- Criminal activities
- Privacy invasion
- Any illegal purposes

**Use responsibly. Stay legal. Stay ethical.**

---

Made with ❤️ by the WiFi Power Team
