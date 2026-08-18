# 🌍 World Weather

**Real-time weather and local time for every capital city in the world.**

A fully self-contained, single-file web application. No build step, no server required — just open `index.html` in any modern browser.

---

## 🚀 Quick Start

1. **Get a free API key** from [OpenWeatherMap](https://openweathermap.org/api) (free tier supports up to 1,000 calls/day).
2. Open `index.html` in your browser.
3. Paste your API key into the yellow notice banner at the top and click **Save & Load Weather**.
4. The app stores your key in `localStorage` — it never leaves your browser.

---

## ✨ Features

| Feature | Details |
|---|---|
| 🌐 **195+ Countries** | Every internationally recognized country + capital |
| 🌡️ **Live Weather** | Current temp, feels-like, humidity, wind, pressure, visibility, cloud cover |
| 🕐 **Live Local Time** | IANA timezone-accurate clock for every capital, updates every second |
| 🌅 **Sunrise / Sunset** | Displayed in local capital timezone |
| 📅 **Hourly Forecast** | 8-step forecast in the detail modal |
| 🔍 **Instant Search** | Search by country name, capital, or ISO code |
| 🌍 **Region Filters** | Africa · Americas · Asia · Europe · Oceania |
| ⭐ **Featured Capitals** | 20 major world capitals shown at the top |
| 📍 **My Location** | Geolocation button shows your current weather |
| °C / °F | Temperature unit toggle |
| 12h / 24h | Time format toggle |
| 🌙 / ☀️ | Dark mode / light mode |
| 🔄 **Refresh** | Manual refresh + automatic 10-minute cache expiry |
| 📱 **Responsive** | Mobile-first, no horizontal scroll |

---

## 🔑 API Key Security

- Your API key is stored **only in your browser's `localStorage`** — it is never transmitted to any server other than OpenWeatherMap's official API.
- The `.gitignore` prevents accidental commit of `.env` files.
- **Never hardcode your API key directly in the HTML** if you plan to share or publish this file.

---

## 🌤️ Weather Data

Powered by [OpenWeatherMap](https://openweathermap.org/) — free tier:
- `/weather` endpoint for current conditions
- `/forecast` endpoint for hourly forecast (every 3 hours, 8 steps)

Weather cache: **10 minutes** per location (reduces API calls).

---

## 🕐 Time Zones

Each capital uses its exact **IANA time zone** (e.g. `Europe/Paris`, `Asia/Kolkata`). Daylight Saving Time is handled automatically by the browser's `Intl.DateTimeFormat` API — no manual DST logic required.

---

## 🛠️ Technical Stack

- **Vanilla JavaScript (ES2022)** — no framework dependencies
- **CSS Custom Properties** — full dark/light theming
- **Intl.DateTimeFormat** — timezone-accurate local times with automatic DST
- **OpenWeatherMap API** — real-time weather data
- **localStorage** — persisted user preferences (unit, theme, time format, API key)

---

## 📁 File Structure

```
world-weather/
├── index.html     ← The entire application (HTML + CSS + JS)
├── .gitignore     ← Prevents accidental key commits
└── README.md      ← This file
```

---

## 🔒 Rate Limiting

The free OpenWeatherMap plan allows **60 calls/minute** and **1,000 calls/day**. The app:
- Caches each location's weather for 10 minutes
- Loads only 24 cards at a time (load more on demand)
- Does not batch-load all 195 countries simultaneously

---

*Made with ❤️ — single-file, zero dependencies, production-ready.*
