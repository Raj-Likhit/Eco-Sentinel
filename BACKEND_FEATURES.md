# Eco-Sentinel Backend Features Summary

The Eco-Sentinel backend is a robust Node.js/Express application designed to act as an automated environmental command center. It continuously ingests air quality data, identifies anomalous pollution spikes, performs spatial attribution to industrial sources, generates AI-powered forensic reports, and models predictive pollutant dispersion.

Here is a comprehensive breakdown of the core features and systems implemented in the backend:

## 1. Multi-Source Data Aggregation Engine
- **Unified Ingestion:** The `DataSourceService` provides a standardized interface for fetching real-time environmental data (PM2.5, NO2, AQI, Humidity) from varied APIs.
- **Provider Integrations:** Supports OpenAQ, PurpleAir, CPCB (Central Pollution Control Board India), and SAFAR (System of Air Quality and Weather Forecasting And Research).
- **Graceful Fallback:** Implements a high-fidelity local mock simulator that automatically kicks in if external APIs fail or API keys are missing, ensuring uninterrupted development and UI testing.

## 2. Automated Environmental Forensics & Attribution
- **Industrial Zone Mapping:** Maintains a curated dataset of key industrial areas (e.g., Cherlapally, Jeedimetla, Patancheru in Hyderabad) with their precise bounding boxes and coordinates.
- **Proximity Calculation:** Automatically triangulates the nearest industrial zone when a pollution spike occurs using Haversine distance calculations.
- **Evidence Analysis:** The `ForensicService` evaluates the "chain of evidence," checking for wind trajectory alignment and simulated satellite spectral matches to compute an attribution confidence score.

## 3. AI-Powered Forensic Reporting
- **Gemini Integration:** Connects to Google Generative AI (`gemini-1.5-flash`).
- **Verdict Generation:** When a threshold is breached (e.g., PM2.5 > 50), the system dynamically constructs a prompt containing the location, pollutant severity, and evidence vectors.
- **Human-Readable Output:** Gemini synthesizes this raw data into a definitive, 2-sentence forensic verdict explaining why a specific industrial zone is the likely source of the discharge.

## 4. Predictive Plume Dispersion Modeling
- **Mathematical Modeling:** The `PlumeService` uses a 2D Gaussian Plume dispersion algorithm (simulating Pasquill stability class D) to model atmospheric pollutant transport.
- **Dynamic Trajectories:** Calculates how pollution will spread based on the industrial source coordinates, initial concentration, wind speed, and wind direction.
- **Spatial Geometry:** Outputs a grid of concentration points (plume geometry) that the frontend can use to draw heatmaps or predictive impact zones over the map.

## 5. Autonomous Regional Mesh Processing
- **Continuous Monitoring:** A background cron job (`processRegionalMesh`) runs automatically every 60 seconds.
- **Threshold Evaluation:** Evaluates live station data against safety thresholds.
- **Mesh Summaries:** Continuously computes and stores a live summary of the monitored region (Average PM2.5, NO2, AQI).

## 6. Persistent Storage & Event Management (Supabase)
- **Incident Logging:** Automatically saves confirmed pollution spikes to the `incidents` table.
- **Relational Integrity:** Links specific forensic metadata (`forensic_evidence` table) and plume models (`predictions` table) to their parent incident.
- **Alert Debouncing:** Checks the database for recent incidents at a given coordinate within the last hour to prevent alert spam for ongoing events.

## 7. Comprehensive RESTful API Suite
The Express server exposes multiple endpoints designed to feed the frontend dashboard:
- \`GET /api/alerts\`: Delivers a chronological feed of forensic alerts, categorizing them by severity (warning vs. critical) and including AI explanations.
- \`GET /api/map/data\`: Provides a heavy payload containing all active pollution points, industrial zones, and predictive plume geometries for Leaflet map rendering.
- \`GET /api/mesh/summary\`: Returns the aggregated live metrics across the entire regional mesh.
- \`GET /api/engine/status\`: Outputs diagnostic health data, including the last scan timestamp, active stations, and active zones.
- \`GET /api/trends\`: Serves simulated 24-hour historical trend data for environmental charting.
- \`POST /api/test/spike\`: A dedicated developer endpoint to artificially trigger a massive pollution event, forcing the forensic engine and plume modeling to run and persist an incident instantly.
