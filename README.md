# 🧠 Oracle 19c Topology Visualization & Monitoring System

A modern, interactive topology and monitoring interface for **Oracle 19c databases**, designed to provide deep visibility into architecture, performance, and root cause analysis through a dynamic, UI-driven experience.

---

## 📌 Overview

This project implements a **visual topology engine** for Oracle 19c environments, combining:

* Real-time performance monitoring
* Interactive architecture exploration
* Root Cause Analysis (RCA) workflows
* Advanced UI/UX (dragging, animations, drill-down panels)

---

## 🏗️ Architecture Components (Oracle 19c)

### 🧩 SGA (System Global Area)

* **Database Buffer Cache**

  * DEFAULT, KEEP, RECYCLE pools
* **Shared Pool**

  * Library Cache
  * Data Dictionary Cache
  * SQL Area
* **Redo Log Buffer**
* **Large Pool**

  * RMAN, Shared Server, XA support
* **Java Pool**
* **Streams Pool** *(deprecated but present in 19c)*
* **In-Memory Column Store** *(12c+)*
* **Memoptimize Pool** *(introduced in 19c)*

---

### ⚙️ Background Processes

* `DBWn` – Database Writer (multiple instances)
* `LGWR` – Log Writer
* `CKPT` – Checkpoint
* `SMON` – System Monitor
* `PMON` – Process Monitor
* `ARCn` – Archiver
* `RECO` – Recoverer
* `LREG` – Listener Registration *(12c+)*
* `MMON / MMNL` – Manageability Monitor
* `MMAN` – Memory Manager (AMM)
* `CJQ0` – Job Queue Coordinator
* `QMNn` – Queue Monitor
* `VKTM` – Virtual Keeper of Time

---

### 🗄️ Multitenant Architecture (CDB/PDB)

* `CDB$ROOT` – Root Container
* `PDB$SEED` – Template Database
* **User PDBs**
* **Application Containers** *(12.2+)*

---

### 💾 Storage Layer

* **Datafiles**

  * SYSTEM, SYSAUX, UNDO, TEMP, USER
* **Control Files**
* **Redo Logs**

  * Online & Archived
* **Flash Recovery Area (FRA)**
* **ASM (Automatic Storage Management)**

---

## 🎛️ Core Features

### 🔗 Interactive Topology Graph

* Physics-based node positioning
* Spring-force layout engine
* Drag-and-drop with snap-to-grid
* Directed connection lines with arrowheads
* Animated data flow visualization

---

### 📊 Drill-Down Panels

* Right-side sliding panel (300–400px)
* Smooth CSS transitions
* Component-level metrics
* Historical sparklines

---

### 🧬 Root Cause Analysis (RCA)

* Guided RCA workflows
* Decision tree navigation
* Correlation matrices
* Intelligent recommendation engine

---

### 📈 KPI Dashboard

* Real-time gauges
* Trend indicators
* Threshold-based color coding
* Embedded mini charts

---

### 🗂️ Tabbed Interface

* **Topology** – Main visualization
* **Performance** – Metrics & KPIs
* **Configuration** – System setup
* **Alerts** – Active issues
* **History** – Event timeline

---

### 🔌 Connection Management

* JDBC connection dialog
* Connection pooling
* Failover handling
* TNS parsing support

---

### 🚨 Alerts & Status System

* Bottom ticker (real-time updates)
* Toast notifications
* Severity classification
* Alert acknowledgment system

---

### 🖱️ Context Menus & Tooltips

* Right-click contextual menus
* Hover tooltips with delay
* Keyboard shortcuts for power users

---

### ✨ Animated Data Flow Engine

* SVG/Canvas-based particle system
* Directional flow rendering
* Speed proportional to throughput
* Color-coded by system health

---

## 🚀 Use Cases

* Oracle DBA monitoring dashboards
* Performance tuning and bottleneck detection
* Real-time system observability
* Training and architecture visualization
* Incident investigation and RCA

---

## 🧱 Tech Concepts (Suggested Stack)

* **Frontend:** React / D3.js / Canvas / SVG
* **Backend:** Node.js / Java (JDBC integration)
* **Data Sources:** Oracle 19c dynamic performance views (`V$` views)
* **Streaming:** WebSockets for real-time updates

---

## 📌 Future Enhancements

* AI-driven anomaly detection
* Predictive performance modeling
* Multi-cluster topology federation
* Integration with cloud (OCI / AWS RDS Oracle)

---

## 📄 License

MIT License (or customize as needed)

---

## 🤝 Contributions

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to improve.

---

## ⭐ Final Note

This project bridges **deep Oracle internals** with **modern visualization systems**, enabling a new level of clarity in database operations and performance engineering.

