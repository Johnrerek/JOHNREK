
# ⚡ JOHNREK - Multi-Vector Unified OSINT Framework

JOHNREK is a lightweight tactical command-line utility designed for automated passive reconnaissance and digital footprint analysis across multiple input vectors (Phone & Email tracking metrics).

---

## 🛠️ Core Features

- **Stealth Browser Emulation:** Implements Playwright headless Chromium drivers coupled with advanced anti-bot mitigation strategies to bypass basic automation gates.
- **Micro-Task Event Simulation:** Simulates character-level typing delay loops to ensure natural integration streams with dynamic frontend application nodes.
- **Local DOM Isolation:** Parses fully hydrated DOM memory buffers via BeautifulSoup4 relative pathing to ensure layout extraction stability.
- **Cache Lifecycle Management:** Enforces an automated "Purge-Before-Write" policy to clear out stale request histories between sequential lookups.
- **Modular Framework Toggling:** Implements clean intercept gates to route development phases seamlessly without altering low-level functions.

---

## 🚀 Installation & Setup

### 1. Environment Requirements
Ensure you have **Python 3.8+** installed on your system. 

### 2. Install Dependencies
Navigate into your project folder containing the source files and execute the pip installer package bundle:
```bash
pip install -r requirements.txt
```

### 3. Initialize Browser Drivers
Since the framework handles dynamic frontend architectures, you must initialize the standalone internal Chromium engine required by Playwright to drive the stealth automation pipeline:
```bash
playwright install chromium
```

---

## 💻 Operational Usage
Invoke the operational framework from your terminal shell using standard target parameter variables:

### 📱 Vector Alpha: Phone Lookup Vector
Executes a cellular carrier verification check against passive validation logs.
```bash
python johnrek -n <phone_number>
```

### 📧 Vector Beta: Email Lookup Vector
*(Note: This pipeline component is currently routed through a minimal maintenance gate loop).*
```bash
python johnrek -e <email_address>
```

---

## 📁 System Blueprint & Directory Layout
```text
johnrek/
│
├── johnrek                # Primary Operational Control Loop
├── requirements.txt       # Framework Library Manifest
├── README.md              # Framework Operations Manual
│
└── .johnrek_cache/        # (Auto-Generated) Isolated Dynamic DOM Store
```

---

## ⚠️ Tactical Disclaimer
This tool is developed for educational purpose. Always ensure explicit authorization metrics are established before running automated profiling tools against structural targets.