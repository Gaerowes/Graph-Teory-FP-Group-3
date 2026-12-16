# Network Installation Planning Using Minimum Spanning Tree (MST)

Interactive geospatial web application for planning minimum-length and minimum-cost infrastructure/cable connectivity across Indonesian tourist destinations using **Minimum Spanning Tree (MST)**, **Kruskal’s Algorithm with Disjoint Set Union (DSU)**, and **OpenStreetMap (Leaflet.js)**.

## 1. Identity

* **Project Title:** Network Installation Planning Using Minimum Spanning Tree (MST)
* **Group:** Group 3
* **Team Members & Student IDs (NRP):**
  * **Padhang Abiyu Fikri** — `5025251014`
  * **Dzulfiqar Rafi'ussunnah** — `5025251011`
  * **Aditya Lingga Mardika** — `5025251158`
  * **Muhammad Faris Alfarrel** — `5025251002`
* **Repository:** `https://github.com/Gaerowes/Graph-Teory-FP-Group-3`


## 2. Problem Statement

* **The Problem:** Regional tourism boards, destination managers, and infrastructure planners managing dozens to hundreds of attractions across Indonesian cities need to link destinations through physical utility cables, fiber lines, or transit corridors. As the number of destinations $V$ grows, the number of possible pairwise links $\frac{V(V-1)}{2}$ increases quadratically—building excessive links inflates installation costs per kilometer, whereas manual route selection risks leaving attractions isolated or creating wasteful closed loops.
* **Target Users:** Regional tourism boards, municipal infrastructure planners, and technical evaluators.
* **Why a Graph Theory Approach Fits:** Simply sorting pairwise distances from a spreadsheet or running pairwise lookups fails because picking the shortest individual pairs clusters links inside dense urban cores—forming redundant closed cycles—while leaving outer destinations disconnected. Modeling destinations as an undirected weighted graph and computing its **Minimum Spanning Tree (MST)** guarantees global connectivity across all $V$ active destinations using exactly $V - 1$ cycle-free links with the minimum possible total distance and installation cost.

---

## 3. Data Explanation

* **Data Source & License:**
  * **Primary Dataset:** *Indonesia Tourism Destination* (`tourism_with_id.csv` from Kaggle — [aprabowo/indonesia-tourism-destination](https://www.kaggle.com/datasets/aprabowo/indonesia-tourism-destination)).
* **Size & Format:** Comma-Separated Values (`.csv`):
  * `indonesia_tourism_clean.csv`: **436 valid rows × 8 columns** (cleaned from 437 raw rows × 13 columns).
* **Fields Used:**
  * `Place_Id` *(Integer)*: Unique identifier for each destination.
  * `Place_Name` *(String)*: Destination name displayed on map labels, checklists, and MST edge tables.
  * `Category` *(Categorical)*: Destination type (`Taman Hiburan`, `Budaya`, `Cagar Alam`, `Bahari`, `Tempat Ibadah`, `Pusat Perbelanjaan`) used for filtering and marker color coding.
  * `City` *(Categorical)*: City/region filter — Yogyakarta (126), Bandung (124), Jakarta (83), Semarang (57), and Surabaya (46).
  * `Price` *(Integer)* & `Rating` *(Float)*: Auxiliary metadata shown in interactive OpenStreetMap node popups.
  * `Lat` & `Long` *(Float)*: Geographic latitude and longitude in decimal degrees used to compute pairwise Haversine distances.
* **Cleaning & Pre-processing:**
  1. Dropped two empty trailing columns (`Unnamed: 11`, `Unnamed: 12`) and unused narrative description fields.
  2. Trimmed leading/trailing whitespace across text fields and verified zero duplicate destinations within each city.
  3. Removed **1 coordinate anomaly** (`Place_Id 9`, *Pelabuhan Marina*, labeled as Jakarta but recorded with coordinates in the Riau Islands), retaining 436 valid Java destinations within latitude `[-8.1979, -5.5871]` and longitude `[106.5238, 112.8217]`.
  4. At runtime, the web app dynamically validates `Lat`/`Long` columns, parses numeric coordinates, and filters out malformed rows (`NaN`).

## 4. How the Graph Is Implemented

* **Vertices ($V$):** Each active tourist destination selected by the user (filtered by city, category, and manual vertex checklist).
* **Edges ($E$):** Every candidate two-way link $(u, v)$ between pairs of active destinations.
* **Graph Properties:**
  * **Undirected:** Links are bidirectional ($w(u, v) = w(v, u)$).
  * **Weighted:** Edge weights represent great-circle geographic distance in kilometers computed via the **Haversine formula** ($R = 6371\text{ km}$):
    $$d(u, v) = 2R \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta \phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta \lambda}{2}\right)}\right)$$
    Estimated installation cost per link is computed dynamically as $\text{Cost}(u, v) = d(u, v) \times \text{Rate}_{\text{IDR/km}}$.
* **Data Structures Used:**
  * **Edge List:** Array of candidate objects `{ u, v, dist }` representing all $\frac{V(V-1)}{2}$ pairwise connections among active vertices.
  * **Disjoint Set Union (DSU / Union-Find):** Hash map `parent` implementing *path compression* (`find`) and component merging (`union`) to detect and prevent closed cycles in near-constant amortized time.
* **Algorithm Applied:** **Kruskal’s Algorithm** implemented from scratch in vanilla JavaScript (without external graph-solver libraries). All candidate edges are sorted in ascending order of Haversine distance and greedily added to the MST if `find(u) !== find(v)` until $V - 1$ edges are selected.
* **Time Complexity:**
  * Generating all pairwise edges takes $O(V^2)$.
  * Sorting $\vert{}E\vert{} = \frac{V(V-1)}{2}$ edges dominates runtime at **$O(\vert{}E\vert{} \log \vert{}E\vert{}) = O(V^2 \log V)$**.
  * DSU cycle checks take $O(\vert{}E\vert{}\,\alpha(V))$, where $\alpha(V)$ is the inverse Ackermann function.

## 5. How to Install / Run

### Requirements
* A modern web browser (Chrome, Edge, Firefox) with internet access to load **OpenStreetMap** map tiles and CDN assets (Leaflet.js, Tailwind CSS, Lucide Icons).
* **Python 3.x** (or any local HTTP server such as VS Code Live Server).
```
python -m http.server 8000
```

> **Important Note on OpenStreetMap Tiles:** Always serve the application over `http://localhost` rather than opening the `.html` file directly via `file://`. OpenStreetMap's tile usage policy requires an HTTP `Referer` header; opening via `file://` may trigger HTTP `403 Access blocked` on map tiles.

### Installation & Run Commands
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Gaerowes/Graph-Teory-FP-Group-3.git](https://github.com/Gaerowes/Graph-Teory-FP-Group-3.git)
   cd Graph-Teory-FP-Group-3
