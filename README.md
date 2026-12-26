<p align="center">
  <img src="appicon.jpg" alt="NightClockTV" width="120">
</p>

<h1 align="center">NightClockTV</h1>

<p align="center">
  Night clock for <b>Android TV, tablets and smartphones</b> — big DSEG7 digits, real-time weather
  (Open-Meteo, no API key), themes, alarms and burn-in protection.<br>
  Pure Java, no Gradle, no frameworks.
</p>

<p align="center">
  <a href="README.pt-BR.md">Português (Brasil)</a>
</p>

---

## Screenshots

Captured on the Android TV emulator (1280×720), English UI.

| | | |
|---|---|---|
| ![Main screen](PROMO/01-clock-weather-en.png)<br><sub>Main screen — clock + weather</sub> | ![Settings](PROMO/02-settings-menu-en.png)<br><sub>Settings — quick themes and language</sub> | ![Colors and clock](PROMO/03-settings-colors-clock-en.png)<br><sub>Custom colors + clock and screen</sub> |
| ![Screen protection](PROMO/04-settings-protection-en.png)<br><sub>Screen protection — anti-burn-in</sub> | ![Weather and city](PROMO/05-settings-weather-city-en.png)<br><sub>Weather, city and 24h chart</sub> | ![City search](PROMO/06-city-search-en.png)<br><sub>City search</sub> |
| ![Alarm](PROMO/07-settings-alarm-en.png)<br><sub>Alarm section (premium)</sub> | ![Alarm editor](PROMO/08-alarm-editor-en.png)<br><sub>Alarm editor</sub> | ![Deep Ocean theme](PROMO/09-main-theme-deep-ocean-en.png)<br><sub>"Deep Ocean" theme applied</sub> |

## Features

**Clock**
- Big DSEG7 digits, size adjustable from 60% to 140%
- 12/24-hour format, optional seconds, blinking colon
- Optional date and month calendar

**Weather**
- Open-Meteo over the internet, no API key; periodic and manual refresh
- City search: curated list + online geocoding (any city in the world)
- 24h view as chart or summary

**Themes and colors**
- 6 quick themes (Amber Night, Deep Ocean, Warm White, Forest Green, Soft Violet, Purple Gray)
- Custom background color, item color and secondary color (color picker)
- Fonts and OLED themes — premium

**Alarm** *(premium)*
- Time + days-of-week repeat
- App sound (generated, 3 beeps of 1 kHz) or system ringtone
- Gentle wake (gradual volume), configurable maximum volume
- Exact alarms via `USE_EXACT_ALARM`

**Screen protection**
- Two-phase anti-burn-in (background + text) with shuffle and configurable interval
- Night dimming adjustable with the remote (up/down)
- System dream/screensaver

**Devices**
- Android TV: D-pad navigation, LEANBACK launcher, TV banner and 10-foot UI
- Tablets and smartphones: touch-optimized UI (dialogs, rows ≥48dp) and phone/tablet launcher category

**Languages**: English (default), Portuguese, French, Italian, Spanish and Chinese (Simplified), with runtime switching.

**Premium** (one-time purchase via Google Play Billing — `nightclocktv_premium`)
- Free: clock, calendar, weather and city search
- Premium: custom themes and colors, fonts, OLED themes, alarm and holiday skip
- Without the Play Store the app degrades gracefully: the purchase section stays hidden and gating remains active

## Installation

Sideload the signed APK with `adb install -r NightClockTV.apk` (on Fire TV, enable *Apps from unknown sources* and use adb over the network). A Google Play Store listing is in preparation.

## Current version

`v1.2.8` — Google Play Billing integrated; gentle wake with continuous volume ramp.

## Credits

- [Open-Meteo](https://open-meteo.com) — weather and geocoding, no API key
- [DSEG7](https://font.dashers.org) — digits font (SIL OFL)
- [Google Play Billing Library 9.2.1](https://developer.android.com/google/play/billing) — in-app purchases
