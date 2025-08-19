🌤 Real-Time Weather App
Overview

This is a real-time weather application built using HTML, CSS, and JavaScript. It fetches live weather data from a weather API (e.g., OpenWeatherMap) and displays the current weather conditions for a given location.

The app is pure frontend, meaning it does not require a backend server. It can be run locally using a browser or deployed on static hosting platforms like Vercel.

Features

Display current temperature (°C/°F)

Show weather condition (Cloudy, Sunny, Rainy, etc.)

Show additional details: humidity, wind speed, pressure

Real-time updates when a location is searched

Works offline for static content (HTML/CSS/JS)

Folder Structure
weather-app/
├── index.html       # Main HTML page
├── style.css        # Styling for the app
├── script.js        # JavaScript logic to fetch API data and update UI
├── assets/          # Images, icons, or other assets
└── README.md        # Project documentation

Setup Instructions (Local)

Clone or extract the project folder.

Open the folder in VS Code.

Run Live Server:

Install the Live Server extension in VS Code.

Right-click index.html → Open with Live Server.

The app should open in your browser at http://127.0.0.1:5500.

Optional: Run with Python server:

python -m http.server 8000


Then open http://localhost:8000 in your browser.

API Configuration

Sign up for a free API key at OpenWeatherMap
.

Open script.js and locate the API key variable:

const apiKey = "YOUR_API_KEY";


Replace "YOUR_API_KEY" with your own key.

Ensure API request URL uses metric units to get Celsius:

https://api.openweathermap.org/data/2.5/weather?q=Visakhapatnam&appid=YOUR_API_KEY&units=metric

Deployment on Vercel

Ensure index.html is at the root folder.

All asset paths should be relative:

<script src="assets/script.js"></script>


In Vercel:

Framework Preset → Other

Output Directory → leave blank or .

Optional: Create vercel.json for routing:

{
  "rewrites": [
    { "source": "/(.*)", "destination": "/index.html" }
  ]
}

How the App Works

User Interaction:

The user opens the app in a browser and enters a city or location in the input field.

Fetch Weather Data:

JavaScript captures the input and sends a GET request to the weather API using the entered city name and API key.

Example API request:

fetch(`https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`)


Process API Response:

The API returns JSON data containing weather info: temperature, humidity, wind speed, pressure, and weather condition description.

JS parses this JSON and extracts relevant fields.

Update User Interface:

JavaScript dynamically updates the HTML elements (like <div> or <span>) with the current temperature, weather condition, humidity, and wind speed.

Optionally, icons/images representing weather conditions are updated.

Error Handling:

If the user enters an invalid city or if the API request fails, an error message is displayed to the user.

Display Real-Time Data:

The app shows the live weather for the entered city, updating the information every time a new city is searched.

Flow Chart
          ┌───────────────┐
          │ User opens app │
          └───────┬───────┘
                  │
                  ▼
       ┌────────────────────┐
       │ Enter city/location │
       └────────┬───────────┘
                │
                ▼
       ┌────────────────────┐
       │ Fetch data from API │
       └────────┬───────────┘
                │
                ▼
       ┌────────────────────┐
       │ Process API response│
       └────────┬───────────┘
                │
                ▼
       ┌────────────────────┐
       │ Update UI with info│
       └────────┬───────────┘
                │
                ▼
       ┌────────────────────┐
       │ Show weather data  │
       │ Temp, Condition,   │
       │ Humidity, Wind etc │
       └────────────────────┘


✅ Key Points

Pure frontend app → no backend required.

API key is mandatory for fetching live data.

Can be run locally or deployed on Vercel or any static hosting.

Ensure relative paths to assets to avoid 404 errors on deployment.

Converts API data to human-readable format (Celsius, description, etc.) in real time.
