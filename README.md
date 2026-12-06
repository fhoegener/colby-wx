# Colby Wx

iPhone web app for the Colby Farms weather station (Madison, AL).

The page reads its numbers from the WeatherApp Apps Script feed attached to the
Colby Farms Weather Log sheet. The feed's address and key are **not** stored here:
open the app once with `?api=<web app URL>&key=<key>` (or fill in the setup screen),
then Share › Add to Home Screen in Safari. The home-screen app keeps that link.

Files:
- `index.html` – the whole app (Now, Rain, Lightning, Storms, Farm)
- `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon.svg` – app icon

Hosted with GitHub Pages (Settings › Pages › Deploy from a branch › main / root).
