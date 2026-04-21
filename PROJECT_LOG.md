# Project Log

## Working Rule

Before starting any new work on this project, read this file first to understand the current state, recent changes, and any active decisions.

## Current Status

- Project name: `car_leasing_check`
- Repository: `https://github.com/CodeInRaw/car_leasing_check`
- Live site: `https://codeinraw.github.io/car_leasing_check/`
- App type: static single-page mileage tracker
- Deployment: GitHub Pages from the `main` branch root

## Progress Summary

### 2026-04-21

- Built the first working version of the lease mileage tracker as a single-file `index.html` app.
- Added local persistence for vehicle details, lease settings, and saved history using `localStorage`.
- Reworked contract inputs into dropdowns for annual mileage packages and lease term.
- Added an optional `+2,500 km` buffer.
- Added a prominent vehicle header and improved the history table to show saved date, odometer, and difference versus plan.
- Published the project to GitHub and enabled GitHub Pages.
- Translated the UI from Ukrainian to English.
- Added a public `README.md` explaining the app, calculation logic, storage approach, and deployment.
- Added inline code comments around the most important logic paths.
- Added project coordination files: `PROJECT_LOG.md` and `PROJECT_SETTINGS.md`.

## Open Notes

- The app currently supports one locally stored vehicle profile at a time.
- There is no backend; all saved data lives in the browser used on that device.
- Any future work should keep the project GitHub Pages compatible unless there is a deliberate decision to introduce a build step or backend.

## Next Useful Improvements

- Add support for multiple saved vehicles with a vehicle switcher.
- Add editable history entries instead of delete-only history management.
- Add optional CSV export for mileage history.
- Add tests if the project later moves beyond a single static file.
