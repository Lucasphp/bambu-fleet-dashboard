# Bambu Fleet Dashboard

A local-first dashboard for monitoring a fleet of Bambu Lab A1 3D printers —
status, progress, layers, remaining time, temperatures, AMS filament and a
camera snapshot for every printer, in a single responsive page.

**Live demo (simulated data):**
[lucasphp.github.io/bambu-fleet-dashboard](https://lucasphp.github.io/bambu-fleet-dashboard/)
— bilingual PT/EN, published with GitHub Pages from the `docs/` folder.

## Why local-first

Bambu Lab printers expose their status over MQTT on the local network (LAN
mode). A small collector running on a home computer subscribes to each
printer, normalizes the status and serves this dashboard on the home network.
No printer data goes to any cloud, and the dashboard keeps working even if the
internet connection drops.

## Architecture

```
Bambu Lab A1 (x4) --MQTT (LAN)--> Collector (home PC) --HTTP/SSE--> Dashboard (phone / PC)
```

- **Collector** — Node.js + TypeScript. One MQTT subscription per printer,
  automatic reconnect, offline detection, status normalization.
- **Dashboard** — responsive web page, one card per printer, live updates.
- **Demo mode** — simulated printers, no hardware needed (`docs/index.html`).
  Bilingual PT/EN toggle; the choice is saved in the browser and the first
  visit follows the browser language.

## Configuration

Copy `config.example.json` to `config.json` and fill in each printer's LAN
address, serial number and access code (shown on the printer screen after
enabling LAN/developer mode). `config.json` is git-ignored and must never be
committed — it contains printer access codes.

## Status

Work in progress. The public demo is ready; the collector is being built and
validated against real printers, read-only first. Remote access from outside
the home network is planned through a private overlay network (Tailscale) —
the dashboard is never exposed directly to the internet.

## License

MIT — see [LICENSE](LICENSE).
