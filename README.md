<div align="center">

# 🏠 PantryPulse

### Smart Home Pantry & Expiry Tracker

**Track inventory. Monitor shelf-life. Eliminate food waste.**

[![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0+-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981?style=for-the-badge)](LICENSE)

---

*PantryPulse is a modular Python application that tracks your pantry inventory, computes real-time shelf-life status, and delivers automated expiry alerts — so you never waste food again.*

</div>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📦 **Inventory Management** | Add, update, and remove pantry items with full metadata |
| 🔍 **Real-Time Expiry Scan** | Classifies items as ✅ Good, ⚠️ Expiring Soon, or 🚨 Expired |
| 🔔 **Dual Alert System** | File-based logging (always active) + SMTP email (opt-in) |
| 🌐 **Web Dashboard** | Premium glassmorphism UI with animated stats & live table |
| 💻 **CLI Interface** | Interactive terminal menu with color-coded output |
| 🛡️ **SQL Injection Safe** | All queries use parameterized placeholders |
| ⚡ **Zero Config** | Auto-creates database on first run — just `python app.py` |
| 🎯 **Per-Item Alerts** | Custom alert thresholds for each item (default: 3 days) |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        PantryPulse                              │
├─────────────┬───────────────────────────────────┬───────────────┤
│  Frontend   │          Backend API              │   Storage     │
│             │                                   │               │
│  index.html │  app.py ──► dao.py ──► db.py ──►  │ pantry_pulse  │
│  style.css  │    │                              │    .db        │
│  app.js     │    ├──► expiry_engine.py           │               │
│             │    └──► notifier.py ──►            │  alerts.log   │
│  main.py    │         (CLI alternative)         │               │
└─────────────┴───────────────────────────────────┴───────────────┘
```

---

## 📁 Project Structure

```
PantryPulse/
├── pantry_pulse/               # Core backend package
│   ├── __init__.py             # Package metadata (v1.0.0)
│   ├── models.py               # PantryItem, ItemStatus, ItemReport
│   ├── db.py                   # SQLite connection manager (WAL mode)
│   ├── dao.py                  # CRUD operations (parameterized SQL)
│   ├── expiry_engine.py        # Expiry classification pipeline
│   └── notifier.py             # FileNotifier + EmailNotifier
├── static/                     # Web frontend
│   ├── index.html              # Dashboard layout
│   ├── style.css               # Glassmorphism design system
│   └── app.js                  # Frontend logic (vanilla JS)
├── app.py                      # Flask API server (web entry point)
├── main.py                     # CLI entry point
├── config.py                   # Centralized configuration
├── requirements.txt            # Dependencies
├── .gitignore                  # Git ignore rules
├── LICENSE                     # MIT License
├── CONTRIBUTING.md             # Contribution guidelines
├── CHANGELOG.md                # Version history
└── README.md                   # This file
```

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.11** or higher

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/PantryPulse.git
cd PantryPulse

# (Optional) Create a virtual environment
python -m venv .venv
source .venv/bin/activate       # Linux/macOS
.venv\Scripts\activate          # Windows

# Install dependencies
pip install -r requirements.txt
```

### Run the Web Dashboard

```bash
python app.py
```

Open **http://localhost:5000** in your browser.

### Run the CLI

```bash
python main.py
```

> **Note:** Both interfaces share the same SQLite database — items added via the web UI appear in the CLI and vice versa.

---

## 🌐 Web Dashboard

The web dashboard features a premium dark theme with glassmorphism design:

- **📊 Stats Cards** — Animated counters showing total, good, expiring, and expired items
- **📋 Inventory Table** — Sortable table with status badges and expiry progress bars
- **➕ Add Item Modal** — Sleek slide-in form with category selection and date pickers
- **✏️ Inline Editing** — Click to edit item quantities directly in the table
- **🔍 Smart Filters** — Category chips and search bar to find items fast
- **🔔 Toast Notifications** — Real-time feedback for all actions

---

## 💻 CLI Interface

```
╔══════════════════════════════════════════╗
║       🏠  PantryPulse v1.0.0            ║
║   Smart Home Pantry & Expiry Tracker     ║
╠══════════════════════════════════════════╣
║   [1]  Add Item                          ║
║   [2]  View Current Stock                ║
║   [3]  Run Expiry Scan                   ║
║   [4]  Update Item Quantity              ║
║   [5]  Remove Item                       ║
║   [6]  Exit                              ║
╚══════════════════════════════════════════╝
```

---

## 🔧 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/` | Serve the web dashboard |
| `GET` | `/api/items` | List all items with computed status |
| `POST` | `/api/items` | Add a new item |
| `PATCH` | `/api/items/<id>/quantity` | Update item quantity |
| `DELETE` | `/api/items/<id>` | Remove an item |
| `GET` | `/api/scan` | Run expiry scan & dispatch alerts |
| `GET` | `/api/stats` | Dashboard statistics |
| `GET` | `/api/categories` | List valid categories |

### Example: Add an Item

```bash
curl -X POST http://localhost:5000/api/items \
  -H "Content-Type: application/json" \
  -d '{
    "item_name": "Whole Milk",
    "category": "Dairy",
    "quantity": 2,
    "purchase_date": "2026-06-25",
    "expiry_date": "2026-07-05",
    "days_to_alert_before": 3
  }'
```

---

## ⚙️ Configuration

### Item Categories

`Dairy` · `Produce` · `Bakery` · `Canned Goods` · `Frozen` · `Beverages` · `Snacks` · `Meat & Seafood` · `Condiments` · `Other`

### Email Alerts (Optional)

Set environment variables to enable SMTP notifications:

```bash
export PANTRY_SMTP_HOST="smtp.gmail.com"
export PANTRY_SMTP_PORT="465"
export PANTRY_SMTP_SENDER="your-email@gmail.com"
export PANTRY_SMTP_PASSWORD="your-app-password"
export PANTRY_SMTP_RECIPIENT="alerts@example.com"
```

When not configured, alerts are written to `~/.pantry_pulse/alerts.log` only.

### Data Storage

Runtime data is stored at `~/.pantry_pulse/`:
- `pantry_pulse.db` — SQLite database
- `alerts.log` — Timestamped alert history

---

## 🧪 Expiry Classification Logic

Each item is classified based on its individual alert threshold:

```
days_remaining = expiry_date - today

if days_remaining < 0          → 🚨 Expired
if days_remaining ≤ threshold  → ⚠️  Expiring Soon
if days_remaining > threshold  → ✅ Good
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Language** | Python 3.11+ |
| **Web Framework** | Flask 3.0+ |
| **Database** | SQLite (built-in `sqlite3`) |
| **Frontend** | Vanilla HTML / CSS / JavaScript |
| **Typography** | Google Fonts (Inter, JetBrains Mono) |
| **Email** | `smtplib` (optional, stdlib) |

---

## 🤝 Contributing

Contributions are welcome! Please read the [Contributing Guide](CONTRIBUTING.md) for details on the development setup, code style, and pull request process.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ❤️ to reduce food waste**

⭐ Star this repo if you find it useful!

</div>
