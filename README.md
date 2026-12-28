# Net Cost Comparator (PWA)

A simple on-device fuel & EV charging cost comparator with fill-up logging.

## Files
- `fuel-cost-comparator.html` — main app
- `manifest.json` — PWA manifest
- `sw.js` — service worker
- `icon-192.png` / `icon-512.png` — app icons

## Local test
Serve the folder with any static server and open `fuel-cost-comparator.html`.

## Stage notes
- **EV charge search (future):** include time to charge as a search/ranking criterion (alongside price and travel time), once charger power and vehicle charge acceptance data are available.
- Refine typography and spacing
- Stronger primary vs secondary button styling
- Inline form validation on Log
- Subtle elevation / cards for station results and history entries
- Light mode option (or follow system preference)
- Bottom sheets for filters or quick actions
- Haptic feedback on key actions when moving to native
- Auto-suggest filling station or charging station based on location data (if available). Use the selected fill-up type (or vehicle type if not hybrid) to decide whether to suggest a fuel station or a charging station.
- When moving to multiple vehicles, reconfigure the app so vehicle selection and adding new vehicles happen on a dedicated configuration screen, rather than being included in the Options tab.
- Add base currency selection in setup. For transactions in other currencies, automatically convert using a fetched exchange rate for the transaction date if foreign transactions are included.
- Review weighted recency + conditions (temperature / journey type similarity) as a future improvement over simple recency weighting for range estimates.
