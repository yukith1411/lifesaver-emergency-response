# 🚑 LIFESAVER • Emergency Response & Hospital Dispatch System

A real-time, responsive web application designed to locate nearby hospitals, calculate optimal emergency routes, and provide live turn-by-turn navigation metrics using open-source mapping and routing technologies.

## ✨ Features

* **Real-Time GPS Tracking:** Acquires high-accuracy user coordinates (`latitude`, `longitude`, and GPS accuracy radius) with live location updates.
* **Emergency Triage Selection:** Supports categorizing emergencies (*Trauma/Accident, Cardiac Arrest, Burn Injury, Stroke, General Emergency*).
* **Dynamic Radius Search:** Scans for medical facilities and trauma centers within customizable search ranges (`10 km` up to `200 km`) using the **Overpass API**.
* **Road-Following Routing:** Calculates the fastest driving route, distance, ETA, and next-turn instructions via **OSRM (Open Source Routing Machine)**.
* **Interactive Map UI:** Built with **MapLibre GL JS** and **OpenStreetMap** tiles, featuring custom animated markers, route glow effects, and live progress tracking.

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3 (Custom Glassmorphism & Material-inspired UI), Vanilla JavaScript (ES6+)
* **Mapping Engine:** [MapLibre GL JS](https://maplibre.org/) & [OpenStreetMap](https://www.openstreetmap.org/)
* **Hospital Data:** [Overpass API](https://overpass-api.de/)
* **Routing & Navigation:** [Project OSRM](http://project-osrm.org/)
* **Icons & Typography:** Font Awesome 6 & Google Fonts (`Inter`)

## 🚀 Getting Started

1. Clone or download this repository.
2. Open `index.html` (or `emergency-response-app.html`) in any modern web browser.
   > **Note:** Because the app uses the browser's Geolocation API (`navigator.geolocation`), it must be served over **HTTPS** or **`localhost`** (e.g., via VS Code Live Server or GitHub Pages) for GPS permissions to work properly.
3. Allow location permissions when prompted, select an emergency type and search range, choose a nearby hospital from the list, and click **Dispatch**.

## 📄 License

This project is open-source and available under the [MIT License](https://opensource.org/licenses/MIT).