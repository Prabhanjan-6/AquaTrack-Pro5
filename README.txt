AQUATRACK COMPLETE NEW PROJECT
================================

This is a separate complete project folder. It does not replace or modify your old project.

INCLUDED ORIGINAL AQUATRACK FEATURES
- Login page and welcome screen
- Six water-footprint categories: cooking, household, washing, bathroom, laundry and other
- Activity-based water-use calculations and result page
- Water usage dashboard, charts, water-saving tips, insights and badges
- Usage history and personal records pages

ADDED FEATURES
- Manual entry of flow rate, total litres and vibration values copied from the Arduino LCD
- Pipe Health Scanner page with scan-point labels, pipe assessment and notes
- Saved per-user sensor readings, vibration comparison graph, water readings graph and scan history
- No ESP32/ESP8266 requirement and no USB COM port requirement in this manual-entry mode

RUN ON WINDOWS
1. Extract this ZIP into a new folder, for example Desktop\AquaTrack_Complete_New.
2. Open that folder in File Explorer.
3. Click the address bar, type cmd and press Enter.
4. Run:
   py -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   python app.py
5. Open http://127.0.0.1:5000 in Chrome.
6. Enter any non-empty username and password to enter the existing demo login flow.

IMPORTANT NOTES
- The old app's login flow accepts any non-empty username/password; it is a demo gate,
  not secure account authentication. Do not expose it publicly with real personal data.
- The original app's water-footprint history/statistics were largely in-memory session
  data. Manual sensor readings are saved in aquatrack_manual_readings.json beside app.py.
- If deploying online, configure persistent storage and proper authentication.
- Chart.js is loaded from a CDN, so the graphs need internet access in the browser.
- Vibration is an experimental screening signal, not proof of a water leak. Compare
  scan points consistently and validate physically before claiming a leak.
- Manual LCD entry is active; this version does not open COM13 or automatically read
  from Arduino serial.
