# Trip Planna 💖

A trip-planning web app for the travel girlies. Enter your destination, dates, and saved spots — get a day-by-day itinerary, live destination weather, and a Pinterest-style vibe board for every stop.

**Live site:** https://daniellem876.github.io/trip-planna-web/

## Features

- **Itinerary builder** — must-sees first, grouped by time of day, paced (relaxed / balanced / packed) with buffers
- **Weather tracking** — destination forecast per trip day via [Open-Meteo](https://open-meteo.com/) (no API key): temps, rain chance, UV, sunrise/sunset & golden hour
- **Weather-aware planning** — outdoor spots get steered to sunnier days; sunset spots schedule around actual sunset
- **Vibe boards** — a Pinterest-style gallery per spot for outfit inspo, mood pins, and photo-spot ideas (paste image links or upload)
- **Group trips (premium concept)** — host itinerary share link, group members, shared spending tracker with settle-up math
- **Local-first** — everything saves in your browser; share links encode the trip in the URL

## Run locally

It's a single static file — just open `index.html`, or:

```bash
python3 -m http.server 8000
```

## Proposal

See [PROPOSAL.md](PROPOSAL.md) for the full product proposal.
