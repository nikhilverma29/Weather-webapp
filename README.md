# Minimal Weather App

A clean, minimal, and responsive weather web application built using standard web technologies. It provides current weather conditions and a 5-day forecast for any city around the world using the OpenWeather API.

## Features

- **Current Weather**: View real-time temperature, "feels like" temperature, humidity, and wind speed.
- **5-Day Forecast**: Clean and simple daily forecast cards showing expected conditions.
- **Geolocation**: Automatically detects and displays weather for your current location on load.
- **Search & History**: Search for specific cities and quickly access your last 5 searched locations via clickable chips.
- **Responsive Design**: Works perfectly on mobile, tablet, and desktop devices.
- **Error Handling**: Graceful error handling for invalid cities and network failures.

## Tech Stack

- **HTML5**: Semantic and accessible document structure.
- **CSS3**: Custom vanilla CSS with CSS Variables. Minimal, clean design avoiding heavy effects.
- **JavaScript (ES6+)**: Vanilla JS for DOM manipulation, API fetching, and data processing. No frameworks or external libraries used.

## Folder Structure

```text
weather-app/
├── index.html        # Main application structure
├── css/
│   └── style.css     # Styling and responsive layout
├── js/
│   └── script.js     # Application logic and API integration
└── README.md         # Project documentation
```

## Setup Instructions

### 1. Run the Project Locally

Since this project uses vanilla HTML, CSS, and JS, you do not need Node.js or any build tools. The OpenWeather API key is embedded directly into the application logic (`js/script.js`) for academic demonstration purposes, so it works immediately.

To avoid CORS issues when fetching data, it's recommended to serve the files using a local development server.

**Option A: Using VS Code Live Server**
1. Open the `weather-app` folder in Visual Studio Code.
2. Install the "Live Server" extension by Ritwick Dey.
3. Right-click on `index.html` and select "Open with Live Server".

**Option B: Using Python**
1. Open your terminal or command prompt.
2. Navigate to the `weather-app` directory.
3. Run the following command (Python 3):
   ```bash
   python -m http.server 8000
   ```
4. Open your web browser and navigate to `http://localhost:8000`.

### 2. Using the App

1. Allow location access if prompted to see your local weather (defaults to Gurgaon, India if denied).
2. Search for any city manually using the search bar.
3. Access recent searches quickly via the clickable chips below the search bar.

> [!NOTE]
> **Academic Disclaimer**: The OpenWeather API key is hardcoded directly inside the source code for ease of evaluation and deployment to GitHub Pages. In a production environment, this key should be hidden behind a backend proxy server to prevent unauthorized access.
