# Car Leasing Mileage Tracker

A lightweight single-page app for tracking lease mileage usage, storing vehicle details locally, and forecasting whether the driver is ahead of or behind the contract plan.

## Features

- Stores vehicle details and history locally in the browser with `localStorage`
- Calculates total lease mileage from:
  - annual mileage package
  - contract term
  - optional `+2,500 km` buffer
- Shows:
  - allowed mileage to date
  - actual mileage used
  - balance versus plan
  - end-of-contract forecast
  - average mileage per day
  - remaining mileage
- Saves dated history entries with odometer value and difference versus plan
- Supports JSON export and import

## Files

- `index.html` — the full app, including HTML, CSS, and JavaScript
- `README.md` — project overview and usage notes
- `PROJECT_LOG.md` — progress log and current status
- `PROJECT_SETTINGS.md` — working instructions and non-sensitive project context

## Local usage

Open `index.html` in any modern browser.

Because the app uses browser `localStorage`, saved data remains available on the same browser and device until it is cleared manually.

## GitHub Pages

This project is suitable for GitHub Pages because it is a static site with no build step.

Repository:

- `https://github.com/CodeInRaw/car_leasing_check`

Published site:

- `https://codeinraw.github.io/car_leasing_check/`

## How the calculation works

1. The app calculates the total contract mileage from the selected annual plan and term.
2. It compares the mileage that should be allowed by the selected date with the mileage actually driven since the contract start.
3. It calculates the difference:
   - positive = over plan
   - negative = under plan
4. It uses the average daily pace to forecast total mileage by the end of the contract.

## Data storage

The app stores one combined state object in `localStorage`, including:

- vehicle name
- lease dates
- lease term
- mileage package
- buffer setting
- odometer values
- saved history entries

## Development

This project intentionally keeps everything in a single HTML file for simplicity and easy deployment.

Before starting new work on the project, read `PROJECT_LOG.md` first to understand the latest status and decisions.
