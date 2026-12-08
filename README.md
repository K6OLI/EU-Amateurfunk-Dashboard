# EU-Amateurfunk-Dashboard

Public **Read-Only** Situational Awareness Dashboard for the **EU Amateurfunk Formulare** Winlink & Emergency Radio form suite (`laxnortheast-eu-design-01`).

- **Live GitHub Pages Viewer:** https://k6oli.github.io/EU-Amateurfunk-Dashboard/
- **Direct HTML File:** https://k6oli.github.io/EU-Amateurfunk-Dashboard/EU-Amateurfunk-Dashboard-Online.html
- **Companion Forms Repository:** https://github.com/K6OLI/EU-Amateurfunk-Formulare

## Security & Architecture
- `index.html` and `EU-Amateurfunk-Dashboard-Online.html` are strictly **read-only** (`doGet` + public `READ_KEY`) and contain **zero** write tokens or `doPost` management code.
- Supports all 6 EU Notfunk forms (`lagemeldung`, `vierfach`, `wetter`, `ems98`, `station`, `bbk`), including **Einsatz- / Übungsname** (`incident_name`) filtering across all tabs and **Event- / Übungs-ID** (`event_id` with GFZ GEOFON / EMSC-CSEM / USGS links) on the EMS-98 tab.
- `EU-Amateurfunk-Dashboard-Local.html` and `WRITE_TOKEN` stay strictly local on Net Control PCs and are never published here.
