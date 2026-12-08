# My Daily Tracker

A personal, installable iPhone web app for food, calories, macros, water, and progress.

## Put it on your iPhone Home Screen
This is a Progressive Web App (PWA). iPhone installation requires the files to be hosted on an HTTPS website.

1. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to a static HTTPS host (for example, a GitHub Pages site).
2. Open the resulting HTTPS address in Safari on your iPhone.
3. Tap Share -> Add to Home Screen -> Add.
4. Launch it from the new Home Screen icon.

Opening the HTML file directly from Files is useful for a quick preview, but it does not provide the full installable-app experience.

## Features
- Daily calorie target and remaining-calorie display
- Breakfast, lunch, dinner, and snack diary
- Calories, protein, carbohydrates, and fat
- Water tracking
- Weight and goal settings
- Seven-day intake history
- Optional meal photo attachment
- Local data storage and JSON backup/export/import

## Important limitations
- Entries are saved in the browser on the device. Export backups periodically; clearing Safari website data can erase the diary.
- Food descriptions do not automatically call an AI service. Enter estimated nutrition values manually, or use ChatGPT to estimate a meal and then add the result.
- Photos are stored with the diary entry locally; they are not analyzed automatically or uploaded.
- Nutrition estimates and calorie targets are approximate. Use package labels when available.
