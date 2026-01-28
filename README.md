# Weather Lookup (OpenStreetMap + Open-Meteo)

This is a client-side web application **generated using ChatGPT** based on the prompt text in [`prompt.txt`](./prompt.txt). It allows users to look up **current weather** for any location by city name or city+state, using the **OpenStreetMap Nominatim API** for geocoding and the **Open-Meteo API** for current weather data.

---

## Features

- **User-friendly interface** with a fixed sidebar for entering a location.
- **Supports Enter key** and button click for searches.
- **Displays top-level summary**:
  - Location (with a hyperlink to OpenStreetMap)
  - Coordinates from both OpenStreetMap and Open-Meteo
  - Temperature
  - Windspeed
  - Wind direction
  - Weather time (GMT)
- **Detailed API output tables** side-by-side:
  - **Coordinate API output** - all key/value pairs from OpenStreetMap API
  - **Weather API output** - all key/value pairs from Open-Meteo API
- **Responsive design**: tables adjust to screen width and maintain spacing.
- **Prettified tables** with subtle shadows, striped rows, and clear headers.
- **No API keys required**.

---

## Usage

1. Open [`index.html`](./index.html) in a web browser.
2. Enter a location (e.g., `Boston, MA`) in the search box.
3. Click **Get Weather** or press **Enter**.
4. View the results:
   - The **top table** shows the main weather summary.
   - The **bottom tables** show detailed API outputs for verification.

---

## Technical Details

- **APIs used**:
  - OpenStreetMap Nominatim API for geocoding:
    ```
    https://nominatim.openstreetmap.org/search?q=[location]&format=json&limit=1&addressdetails=1
    ```
  - Open-Meteo API for weather:
    ```
    https://api.open-meteo.com/v1/forecast?latitude=[latitude]&longitude=[longitude]&current_weather=true&temperature_unit=fahrenheit
    ```
- **Technologies**:
  - HTML5
  - CSS3 (flexbox for layout, table styling)
  - JavaScript (Fetch API for AJAX requests)
- **Security / Best Practices**:
  - All input is URL-encoded before API calls.
  - All output is HTML-encoded to prevent injection.

---

## Notes

- Coordinates displayed in the top table combine OpenStreetMap and Open-Meteo results for clarity.
- Weather time is displayed **as returned by the API in GMT**; no timezone conversion.
- Designed to work **entirely client-side**, no backend required.

---

## License

This project is open-source and available under the MIT License.

---

**Generated using ChatGPT**

