<img width="2554" height="1183" alt="review" src="https://github.com/user-attachments/assets/daa31d6d-23c6-4a4c-93a1-bedec9bcf3ab" />
# GSM Atlas — Offline GSM-1800 Network Planning Tool

An offline, single-file web application for frequency-territorial planning of GSM-1800 cellular networks, created to help junior Telematics students at KSTU named after I. Razzakov (Kyrgyz-German Technical Institute) build and adjust coverage maps faster and with fewer manual drafting errors.

- **Live Demo:** [Открыть GSM Atlas](https://bndixh.github.io/gsm-atlas/)
- **Engineering Report:** [Download Report (PDF)](docs/Nuernberg_Plan_29.docx)
- **Reference A3 Map:** [View A3 Map (PDF)](docs/Нюрнберг_GSM-1800_A3.pdf)

## Why This Project Exists

During the Mobile Communications course project at KSTU, designing a complete GSM-1800 frequency-territorial plan meant performing every step by hand: calculating traffic load, sizing base stations, computing cell radii across terrain types, placing coverage circles accurately to scale, checking co-channel interference, and manually drafting the final A3 map in CorelDRAW.

That process required significant time and careful manual effort. After finishing the original Nuremberg plan manually, I built GSM Atlas so future cohorts of younger students can focus on understanding radio-planning engineering trade-offs rather than spending hours redrawing shapes and scaling circles by hand.

## Key Features

- **Fully offline, zero-setup architecture:** Runs directly in a modern browser from a single HTML file without requiring a backend server or external map APIs.
- **Interactive coverage & boundary planning:** Handles city boundaries and clipped cell geometries as GeoJSON-style MultiPolygon structures with zoom/pan controls and interactive editing tools.
- **RF & frequency-reuse configuration:** Supports configurable radio profiles (e.g., 1795 MHz GSM-1800 COST-231 Hata parameters), terrain clutter categories (center, city, suburb, rural), and frequency-group assignment (e.g., cluster size $K = 5$).
- **Co-channel interference checking:** Validates station pairs and signal-to-interference thresholds on the map.
- **Print-ready A3 layout settings:** Configured for academic submission maps (e.g., scale 1:55,000, A3 sheet layout).
- **Bundled offline assets:** Includes a Nuremberg demo project (`demo.json`, 32 base stations), ten map backgrounds, and two radio profiles.
- **Scriptable API (Browser & Node.js 20+):**
  - Core API: `GSMAtlas.normalize(projectJSON)`, `GSMAtlas.editText(d, edits, keepShapes)`, `GSMAtlas.auto(d, 'plan'|'build'|'groups'|'patch')`, `GSMAtlas.stats(d)`, `GSMAtlas.validLine(d, stationA, stationB)`.
  - Browser helpers: `project()`, `apply(text)`, `open(project)`, `action(command)`.

## Getting Started

### Option 1: Browser (No Installation)

1. Download or clone this repository.
2. Open `index.html` in Chrome, Firefox, or Edge.
3. Explore the bundled Nuremberg demo or import your own `.geojson`, `.json`, `.kml`, `.csv`, `.jpg`/`.png`, or `.pdf` map background.

### Option 2: GitHub Pages

Enable **Settings → Pages → Deploy from branch** (`main` / `/ (root)`) to launch the app directly via HTTPS.

## Screenshots

### Original manual A3 map drafted in CorelDRAW

![Original manual A3 map drafted in CorelDRAW](docs/manual-coreldraw.png)

### Interactive planning view inside GSM Atlas

![Interactive planning view inside GSM Atlas](docs/gsm-atlas-ui.png)

## Engineering Transparency & AI-Assisted Development

- **AI-assisted development:** AI coding tools were used to accelerate HTML/CSS/JavaScript implementation and refactoring. I personally defined the engineering domain requirements, student workflow, propagation/frequency-planning rules, demo map scenario, and manual verification against my completed course calculations.

## License

This project is licensed under the [MIT License](license).
