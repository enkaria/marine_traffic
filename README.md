# marine_traffic

Data extraction pipeline for MarineTraffic AIS API and bulk data exports.

## Overview

[MarineTraffic](https://www.marinetraffic.com) provides vessel tracking data via two main paths:

- **AIS API** — REST endpoints for live and historical vessel positions, voyage data, port calls, and fleet monitoring
- **Data Export** — bulk CSV/JSON downloads of historical AIS records and vessel metadata

This repo contains scripts and tooling to pull from both sources, normalize the output, and feed downstream pipelines.

## Data Sources

### AIS API

MarineTraffic exposes a tiered REST API. All calls require an API key passed as a query parameter (`apikey`).

Key endpoint groups:

| Group | What it returns |
|---|---|
| `getVesselTrack` | Position history for a single vessel (MMSI) |
| `getExpectedArrivals` | Expected arrivals at a port |
| `getVesselMasterData` | Static vessel info (name, type, flag, dimensions) |
| `getVoyageForecasts` | ETA and destination predictions |
| `getFleetPositions` | Current positions for a fleet or vessel list |

Base URL: `https://services.marinetraffic.com/api/<endpoint>/<apikey>`

Response format: JSON (default) or CSV, controlled by `msgtype` param.

Rate limits and record quotas vary by subscription tier. The API deducts credits per call — check the [API credit calculator](https://www.marinetraffic.com/en/p/api-services) before running bulk pulls.

### Data Export (Bulk)

MarineTraffic's Data Export service provides scheduled or on-demand bulk files:

- **AIS Position Reports** — raw NMEA-decoded position messages, typically delivered as compressed CSV
- **Vessel Registry Snapshots** — full vessel database exports (MMSI, IMO, name, type, flag)
- **Port Calls** — arrival/departure events with timestamps and berth info

Exports are delivered via SFTP or a download link depending on contract type. File format is CSV with a defined column schema per data type.

## Extraction

### API Pull

```bash
python extract/api_pull.py \
  --endpoint getVesselTrack \
  --mmsi 123456789 \
  --from_date 2024-01-01 \
  --to_date 2024-01-31 \
  --out data/raw/vessel_track.json
```

### Bulk Export Ingest

```bash
python extract/bulk_ingest.py \
  --source data/exports/ais_positions_20240101.csv.gz \
  --type ais_positions \
  --out data/raw/
```

## Output Schema

Normalized records land in `data/processed/` as newline-delimited JSON. Core fields across all record types:

| Field | Type | Notes |
|---|---|---|
| `mmsi` | string | 9-digit vessel identifier |
| `imo` | string | IMO number (may be absent for small vessels) |
| `timestamp` | ISO 8601 | UTC |
| `lat` | float | WGS84 |
| `lon` | float | WGS84 |
| `speed` | float | knots (SOG) |
| `course` | float | degrees (COG) |
| `status` | int | AIS navigational status code |

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env
# add MARINETRAFFIC_API_KEY to .env
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `MARINETRAFFIC_API_KEY` | yes | API key from MarineTraffic account |
| `MT_SFTP_HOST` | bulk only | SFTP host for export delivery |
| `MT_SFTP_USER` | bulk only | SFTP username |
| `MT_SFTP_KEY_PATH` | bulk only | Path to SSH private key |

## References

- [MarineTraffic API Docs](https://www.marinetraffic.com/en/ais-api-services/documentation)
- [AIS Message Types (ITU-R M.1371)](https://www.itu.int/rec/R-REC-M.1371/en)
