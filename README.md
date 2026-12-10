# Skyline Weather

A responsive weather app that shows the forecast for your current location, with city search and a 7-day outlook.

**Live demo:** https://buddhadebsadhukhan100.github.io/Skyline-Weather/
![Skyline Weather screenshot]<img width="1080" height="2340" alt="Screenshot_20261210_122723_Chrome" src="https://github.com/user-attachments/assets/e0cb4658-fa4c-460f-9e7b-683e6c8c7499" />

## Features

- Detects your location on load and shows local weather, with a fallback to your last searched city
- City search with multiple matches to choose from
- Current temperature, feels-like, humidity and wind speed
- 24-hour temperature chart drawn in SVG, with no chart library
- 7-day forecast with daily highs, lows and chance of rain
- °C / °F toggle, remembered between visits
- Background sky changes with the weather and time of day
- Responsive layout, keyboard-friendly, and respects reduced-motion settings

## Built with

- HTML, CSS and vanilla JavaScript (no frameworks, no build step)
- [Open-Meteo](https://open-meteo.com/) forecast and geocoding APIs (no API key needed)
- Browser Geolocation API
- localStorage for saved city and unit
- Inline SVG for the hourly chart

## What I learned

- Fetching and handling data from a REST API with async/await and error handling
- Working with browser permissions (geolocation) and graceful fallbacks
- Building a custom chart from raw data without a charting library
- Designing a responsive, accessible interface

## Run locally

Download `index.html` and open it in a browser. Location access needs a secure address (https or localhost), so use the live demo link for that feature.
