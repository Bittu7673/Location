# Location Demo (Educational)

A transparent, consent-based geolocation demo page.

## What it does
- Shows a button: "আমার লোকেশন শেয়ার করতে চাই" (I want to share my location)
- Clicking it triggers the browser's own permission popup
- Only if the user clicks "Allow" does the page show latitude, longitude, accuracy, and a map link
- If the user clicks "Block", nothing is tracked — the page explains that clearly

## Why this is safe to deploy
- Uses `navigator.geolocation.getCurrentPosition()` — the standard browser API
- This API **always** requires explicit, visible user permission; there is no way to get location silently via a link click
- No data is sent anywhere — everything happens in the visitor's own browser

## How to deploy on GitHub Pages
1. Create a new repository (e.g. `location-demo`)
2. Upload `index.html` to the repo root
3. Go to Settings → Pages → select branch `main`, folder `/root` → Save
4. Your page will be live at `https://<your-username>.github.io/location-demo/`

Note: Geolocation API only works over HTTPS or localhost — GitHub Pages serves HTTPS by default, so this works out of the box.
