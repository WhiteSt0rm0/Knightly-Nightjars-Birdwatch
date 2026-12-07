# BirdWatch – Aplicație Web GIS

Aplicație Web GIS pentru explorarea speciilor de păsări din România în funcție de locația utilizatorului și raportarea observațiilor din teren

---

## Structura Proiectului

```text
ProiectISI/
├── backend/                     # Server REST & GeoJSON în Python Flask
│   ├── app.py                   # Entrypoint Flask (servește API + frontend)
│   ├── config.py                # Configurare mediu, limite România (WGS84)
│   ├── db.py                    # Conexiune Supabase PostGIS, Storage + Demo Mode
│   ├── requirements.txt         # Dependențe Python
│   ├── .env.example             # Template variabile de mediu
│   └── routes/
│       ├── auth.py              # Register/Login (bcrypt + JWT) cu roluri amator/specializat
│       ├── species.py           # Catalog specii + căutare în rază (ST_DWithin)
│       ├── observations.py      # Formular observații + coadă validare specialist
│       └── gis.py               # Endpoint-uri GeoJSON (puncte + poligon ST_ConvexHull)
├── frontend/                    # Interfață Web GIS cu ArcGIS Maps SDK for JS 4.30
│   ├── index.html               # Layout principal (hartă, panou lateral, modal auth)
│   ├── css/styles.css           # Stiluri responsive
│   └── js/
│       ├── config.js            # Configurare API, basemap și Feature Service
│       ├── api.js               # Client REST pentru backend-ul Flask
│       ├── map.js               # MapView, Locate, GraphicsLayer, GeoJSONLayer, FeatureLayer
│       └── app.js               # Logica UI (căutare rază, formular, validare)
├── database/                    # Scripturi SQL pentru Supabase PostgreSQL + PostGIS
│   ├── 01_schema.sql            # Extensia PostGIS, tabele, index GIST, trigger & funcții SQL
│   ├── 02_storage_and_rls.sql   # Bucket Storage 'observation-photos' & politici RLS
│   └── 03_seed_sample.sql       # Date demo inițiale (specii + observații România)
├── scripts/                     # Scripturi ETL (pregătire date)
│   ├── parse_ebd.py             # Parsare & agregare eBird TSV România -> PostGIS
│   └── enrich_species.py        # Îmbogățire specii via Wikipedia RO & iNaturalist API
├── gis/
│   └── sample_observations.geojson
└── docs/
    └── GIS_RESOURCES.md         # Inventar complet resurse GIS (dataset-uri, layers, services)
```