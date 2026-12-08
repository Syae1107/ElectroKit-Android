ELECTROKIT v1.0 — Electronics Toolbox

RUN LOCALLY
1. Extract the ZIP.
2. Open the ElectroKit folder in VS Code.
3. Open index.html in a browser, or use the Live Server extension.
No npm packages, account, API keys, or Firebase are required.

HOST ON GITHUB PAGES
Upload index.html, style.css, script.js, icon.svg and README.txt to the root of a repository.
In repository Settings > Pages, deploy from a branch (main / root).

TOOLS
- Resistor colour code: 4, 5, 6 bands, tolerance and temperature coefficient.
- Ohm's Law: six pairs of positive known values, with unit conversion and power.
- Voltage divider: ideal unloaded divider, output, current and resistor power.
- Datasheet library: ten curated references, searchable by category or keyword.
- ESP32 DOIT DevKit V1: interactive 30-pin board, common interfaces and cautions.
- Light/dark theme stored locally where supported.

LIMITATIONS
This is a static web app, not an Android APK or circuit simulator. The calculators and built-in reference notes work from local files without internet; external documentation links require internet. Hosted web pages do not have an offline service worker in this version. The ESP32 pinout is for the common 30-pin DOIT WROOM board; check the actual board. Calculations are ideal and do not replace component datasheets, load analysis, or electrical safety checks. Ohm's Law supports strictly positive inputs only. The library contains links, not bundled PDF files.

REFERENCE LINKS
Manufacturer and technical references are linked inside the app. ESP32 hardware guidelines: https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32/schematic-checklist.html
Board reference: https://www.espboards.dev/esp32/esp32doit-devkit-v1/
