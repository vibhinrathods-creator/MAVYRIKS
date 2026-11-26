# MAVYRIKS
> **Real-Time Autonomous Warehouse Digital Twin & Fleet Orchestration Platform** — upgrading quick-commerce dark stores into self-optimizing fulfillment hubs using existing overhead CCTV cameras, Graph Theory, and Predictive Slotting with **zero ₹2–5 Crore hardware retrofits**.

**Built by Team BRYVEN BROTHERS**

---

## 1. The Problem & Our Solution

### The Problem
Quick-commerce dark stores (like Zepto, Blinkit, or 3PL hubs) operate under strict **10-minute SLAs**. Traditional Warehouse Management Systems (WMS) assign static shortest paths. When multiple pickers converge on high-demand items in the same narrow aisle:
- Aisle congestion spikes and pick-to-pack times drop by **35–40%**.
- Fallen boxes or spills create silent bottlenecks that standard WMS tools cannot detect.

### The MAVYRIKS Solution
MAVYRIKS turns existing overhead CCTV cameras into a live spatial brain for manual and semi-automated warehouses:
1. **Real-Time Floor Perception:** Maps workers and fallen obstacles via standard CCTV/webcam feeds onto a live **12×12 digital coordinate grid**.
2. **Dynamic Congestion Rerouting:** Recalculates picker paths every **500ms** around traffic and blockages (like Google Maps for warehouse aisles).
3. **Overnight Predictive Slotting:** Uses order-history affinity math to place frequently co-ordered SKUs closer to dispatch, cutting shift walking distance by **~28%**.

---

## 2. System Architecture

```text
[ Overhead Camera / Webcam ]
            │
            ▼  (Video Frames)
┌───────────────────────────┐
│  SERVICE 2: VISION ENGINE │  --> YOLOv8n + Homography Matrix + Kalman Filter
└───────────────────────────┘
            │
            │  HTTP POST (/api/vision/update) every 500ms
            ▼
┌───────────────────────────┐
│  SERVICE 1: CORE BACKEND  │  --> Time-Dependent A* Router + 2-Opt TSP + FP-Growth
└───────────────────────────┘
            │
            │  WebSocket (/ws/live) & REST API
            ▼
┌───────────────────────────┐
│  SERVICE 3: WEB PLATFORM  │  --> Manager Digital Twin + Picker Mobile Co-Pilot
└───────────────────────────┘
```

---

## 3. Core Modules & Tech Stack

### Service 1: Core Backend, Routing & Analytics (`/backend`)
* **Tech:** Python, FastAPI, WebSockets, NumPy
* **Floor Topology (`warehouse_topology.py`):** Models the warehouse as a 12×12 graph of Racks (impassable SKU shelves), Aisles, Golden Zones (high-speed dispatch racks), and Packing Stations.
* **Dynamic Congestion Router (`graph_router.py`):** Uses **Time-Dependent A\* Search** with Manhattan heuristics where edge weights update every 500ms based on live aisle density ($\rho_v$) and obstacles:
  $$w(u, v) = d(u, v) \cdot \left(1 + 4.5 \rho_v^2 + 2.0 e^{-0.15 \Delta t_v}\right) + 10^5 \cdot \mathbb{I}_{\text{blocked}}(v)$$
  Multi-item orders are sequenced via **2-Opt Traveling Salesperson (TSP)** optimization.
* **Predictive Slotting (`slotting_optimizer.py`):** Runs **FP-Growth** Market-Basket Analysis on historical orders to surface high-lift SKU pairs (e.g., *Milk + Bread*) for Golden Zone placement.
* **Queueing Telemetry (`queue_metrics.py`):** Applies **Little’s Law ($L = \lambda W$)** to track live throughput, picker utilization, and SLA breach risk.

### Service 2: Computer Vision & Spatial Perception (`/vision`)
* **Tech:** Python, OpenCV, Ultralytics YOLOv8n, SciPy
* **Projective Homography (`homography.py`):** Maps angled 4-point CCTV trapezoid feeds onto a flat top-down 12×12 coordinate grid using a $3\times3$ Homography Matrix ($\mathbf{H}$).
* **Detection & Tracking (`yolo_detector.py`, `kalman_tracker.py`):** Detects pickers and fallen obstacles with YOLOv8n, maintaining flicker-free worker IDs (`W1`, `W2`, `W3`) via **Kalman Filters & Hungarian Assignment**.
* **Gaussian Kernel Density (`density_field.py`):** Computes smooth 2D Gaussian density fields (`0.0` to `1.0`) around workers instead of rigid zone thresholds.
* **Headless/Live Dual Mode (`pipeline.py`):** Supports live webcam demos on stage or headless synthetic simulation inside Docker.

### Service 3: Digital Twin & Picker Co-Pilot UI (`/frontend`)
* **Tech:** React, TypeScript, Tailwind CSS, Nginx
* **Manager Command Center (`CommandCenterLayout.tsx`):**
  * **Live 12×12 Digital Twin:** Renders animated worker trajectories, Bezier-curved routes, green-to-red aisle heatmaps, and pulsing obstacle alerts.
  * **KPI Telemetry Bar:** Real-time Cycle Time, SLA Compliance %, Congestion Index, and Worker Utilization.
  * **Flash Surge Simulator:** Injects 25 sudden orders on demand to stress-test live rerouting.
  * **Slotting AI Panel:** Displays FP-Growth recommendations and projected walking-distance savings.
* **Picker Mobile Co-Pilot (`PickerMobileTerminal.tsx`):** Wrist-mounted mobile view showing target SKU, rack coordinates, mini-map, instant reroute alerts, and hands-free **Web Speech API** pick confirmation.

---

## 4. Quick Start & Local Setup

### Option A: Full Stack via Docker Compose (Recommended)
```bash
# 1. Clone the repository
git clone https://github.com
cd MAVYRIKS

# 2. Build and launch all services (Nginx routes /api & /ws on port 80)
docker compose up --build
```
- **Manager Dashboard & Mobile Co-Pilot:** `http://localhost`
- **Backend API Docs (Swagger):** `http://localhost:8000/docs`

### Option B: Run Services Individually (Development)
1. **Backend:**
   ```bash
   cd backend
   pip install -r requirements.txt
   uvicorn main:app --reload --port 8000
   ```
2. **Vision Engine:**
   ```bash
   cd vision
   pip install -r requirements.txt
   python pipeline.py --source 0   # Use --headless for synthetic mode
   ```
3. **Frontend:**
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

---

## 5. API Data Contracts

| Flow | Endpoint / Protocol | Payload Summary |
| :--- | :--- | :--- |
| **Vision $\rightarrow$ Backend** | `POST /api/vision/update` (500ms) | `{"workers": [{"id": "W1", "x": 3, "y": 5}], "obstacles": [{"x": 4, "y": 5, "type": "fallen_box"}], "aisle_density": {"Aisle_1": 0.25}}` |
| **Backend $\rightarrow$ Frontend** | `WS /ws/live` | Broadcasts full grid state, recalculated A* waypoints, active blockage alerts, and Little's Law KPIs. |
| **Picker $\rightarrow$ Backend** | `POST /api/orders/pick` | `{"worker_id": "W1"}` — confirms pick and assigns the next 2-Opt TSP waypoint. |

---

## 6. Live Demo Walkthrough (Judge Flow)
1. **Normal Picking:** Move markers/people in front of the overhead camera and watch Picker `W1` follow the cyan Bezier route in real time.
2. **Dynamic Obstacle Reroute:** Drop a box into an active aisle—within **500ms**, the grid cell turns red, an alert triggers on the Manager Dashboard, and `W1`'s path bends around the adjacent aisle.
3. **Flash Surge Stress Test:** Trigger **Simulate Flash Surge** (25 orders) to demonstrate congestion heatmaps rebalancing while SLA compliance stays above **95%**.
4. **Overnight Slotting AI:** Open the Slotting tab to inspect FP-Growth affinity pairs and projected **~28% walking distance reduction**.

---

## 7. Team BRYVEN BROTHERS & Repository Structure
- `feat/backend` — Core Routing, 2-Opt TSP & Queueing Engine (`/backend`)
- `feat/vision` — YOLOv8n, Projective Homography & Kalman Tracking Pipeline (`/vision`)
- `feat/frontend` — Manager Digital Twin & Picker Mobile Co-Pilot (`/frontend`)
