# ColdMile — Real-Time Winter EV Range Planner

**Live Demo:** [https://coldmile.amplify.app](https://coldmile.amplify.app)

## Problem

Cold temperatures can reduce lithium-ion EV range during Indian winters due to slower battery chemistry and cabin-heating demand. Dashboard ratings assume ideal ambient temperatures and don't reflect live local weather or battery chemistry.

## Solution

ColdMile calculates real-time winter EV range by combining live and hourly weather from Open-Meteo with NMC vs. LFP cold-weather decay factors and cabin-heater draw. It visualizes a 24-hour range curve and recommends the warmest **Smart Departure** window so drivers can plan trips with confidence.

## Features

- **30+ Indian 2W & 4W EVs + Custom EV specs** (32 built-in models across scooters, motorcycles, hatchbacks, SUVs, and sedans, plus custom rated range, chemistry, and vehicle type)
- **Bottom-sheet EV picker** with instant search, category tabs (`All | 2-Wheelers | 4-Wheelers | Custom`), and mobile-native touch targets
- **Live Indian city search** powered by the Open-Meteo Geocoding API
- **GPS auto-detect with reverse geocoding** to display the resolved city/state name and live temperature
- **24-hour estimated range curve** (Chart.js) and dynamic **Trip Status** (`Safe` / `Tight` / `Won't Make It`)
- **Smart Departure suggestion** highlighting the warmest departure window and actionable tips
- **Dark & light mode** toggle with minimalist cobalt/charcoal styling
- **Full pre-flight input validation** before calling the backend

## Architecture & AWS Stack

- **Frontend:** Static HTML, Tailwind CSS, and Chart.js hosted on **AWS Amplify Gen 3** (`ap-south-1`), configured via [amplify.jsonc](amplify.jsonc)
- **Backend:** **AWS Lambda Function URL** (`Node.js 22.x`, `ap-south-1`)
- **External APIs:**
  - [Open-Meteo](https://open-meteo.com/) Weather & Geocoding APIs
  - [BigDataCloud](https://www.bigdatacloud.com/) Reverse Geocoding API

```text
Browser (Amplify Gen 3)
  ├── Open-Meteo Geocoding API  (city search)
  ├── Open-Meteo Forecast API   (live header temp)
  ├── BigDataCloud API          (GPS reverse geocoding)
  └── AWS Lambda Function URL   (winter range model + 24h forecast curve)
```

## AI Tools Disclosure

Built with assistance from **Google Antigravity** and **Gemini**.
