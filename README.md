# Trip Planner

A minimalist trip-planning web app. Enter your destination, dates, and the places you want to visit — get a day-by-day itinerary, destination weather, and a gallery for every stop.

**Live site:** https://daniellem876.github.io/trip-planna-web/

## Features

- **Landing page** — plan a solo trip, plan a group trip, or open My trips
- **My trips** — every trip you plan is saved in the browser and can be reopened or deleted

- **Itinerary builder** — must-sees first, grouped by time of day, with buffers between stops
- **Weather tracking** — destination forecast per trip day via [Open-Meteo](https://open-meteo.com/) (no API key): temps, rain chance, UV, sunrise/sunset & golden hour
- **Weather-aware planning** — outdoor spots get steered to sunnier days; sunset spots schedule around actual sunset
- **Galleries** — a Pinterest-style board per place for outfit ideas, mood references, and photo spots (paste image links or upload)
- **Group trips (premium concept)** — host itinerary share link, group members, shared spending tracker with settle-up math
- **Local-first** — everything saves in your browser; share links encode the trip in the URL

## Run locally

It's a single static file — just open `index.html`, or:

```bash
python3 -m http.server 8000
```

## Proposal

See [PROPOSAL.md](PROPOSAL.md) for the full product proposal.
