# Daily Spending

Daily expense tracker with today/previous-day lists. Single `index.html`, dark OLED theme, localStorage.

## Features

- Add expense: description + amount (Rp)
- Today list + previous days list
- Delete entries
- Data in `localStorage`

## Tech

- Vanilla HTML / CSS / JS, no framework, no build step
- Android: WebView wrapper around `index.html`

## Run

Open `index.html` in a browser, or install the APK.

## Build APK

```
gradle :app:assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`
