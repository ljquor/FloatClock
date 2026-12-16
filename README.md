# Float Clock PWA 0.2

A browser-based Float-style bedside clock. No Mac or Xcode is required for this PWA build.

## Features
- Floating gradient digits and slow ambient aurora movement
- Live time and date
- 12/24-hour format and optional seconds
- Clean display mode
- Best-effort Screen Wake Lock request (browser/iOS support varies)
- Home Screen web-app manifest and icons

## Install on iPhone
1. Publish this repository with GitHub Pages.
2. Open the deployed HTTPS page in Safari.
3. Tap Share -> Add to Home Screen.
4. Launch the icon from the Home Screen; rotate to landscape for bedside layout.
5. Connect the charger and keep the app in the foreground for the fullscreen clock.

## Charger automation (best effort)
After deployment, open Shortcuts -> Automation -> + -> Charger -> Is Connected.
Add an action to open the deployed Float Clock URL (or Open App if iOS lists the installed web app).
Choose Run Immediately if offered.
iOS may require the device to be unlocked or user interaction; automation cannot reliably force a web app to take over the lock screen. It does not replace StandBy.

## StandBy
StandBy is an iOS system feature. This PWA cannot install a WidgetKit extension, provide a native StandBy widget, or replace Apple's built-in clock face. To show system StandBy, enable Settings -> StandBy, connect power, and place the iPhone on its side while stationary.

## Visual note
This is an original approximation inspired by a colorful floating-digit clock aesthetic, not Apple's original source artwork or an exact reproduction.
