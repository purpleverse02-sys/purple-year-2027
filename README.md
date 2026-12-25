# The Purple Year 2027

A mobile-friendly BTS × ARMY calendar project.

## Folder structure

- `index.html` — page structure and event dialog
- `css/style.css` — layout, colors and mobile styling
- `js/events.js` — built-in BTS/ARMY dates
- `js/app.js` — calendar rendering, date selection, custom events, storage and reminders
- `manifest.json` — installable web app settings
- `sw.js` — basic offline cache
- `assets/` — app icons

## Features

- All dates are clickable buttons and visibly highlight when selected.
- Today's date is highlighted when the device date falls in 2027.
- Built-in BTS/ARMY dates and events.
- Add your own event to any date; custom events are saved in browser local storage.
- Delete your own custom events.
- Save a reminder preference for a date.
- Notification checks run while the app is open.
- Month navigation by buttons, month dots and mobile swipe.
- Basic offline support after the app has been loaded once.

## Run it

Open `index.html` in a browser for a basic preview. For install/offline support, publish the folder to an HTTPS host (for example GitHub Pages) or use localhost. Service workers do not work from ordinary `file://` URLs.

## Reminder limitation

This project checks reminders while the page/app is running. Browser notification permission is required. It does not include a push-notification server, so it cannot guarantee reminders while the app is fully closed or the device is offline.

## Editing built-in events

Open `js/events.js`. Event keys use `month-day`, for example `"12-30"` for 30 December. Custom events added from the app are stored separately in the browser.
