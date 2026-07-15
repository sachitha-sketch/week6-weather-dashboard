# Weather Dashboard

**Author:** Sachitha

## Overview

The **Weather Dashboard** is a command-line Python application that retrieves real-time weather information using the **OpenWeatherMap API**. It allows users to search for weather conditions in cities worldwide, view a 5-day forecast, manage favorite cities, and cache API responses to reduce unnecessary requests.

The project demonstrates Object-Oriented Programming (OOP), API integration, JSON processing, file handling, modular programming, exception handling, and unit testing.

---

# Features

* Current weather by city
* 5-day weather forecast
* Weather condition icons
* Temperature, humidity, pressure, and wind information
* Favorite cities management
* Local API response caching
* Automatic cache cleanup
* Error handling for API and network failures
* Interactive command-line interface
* Unit tests

---

# Project Structure

```text
week6-weather-dashboard/
│
├── weather_app/
│   ├── __init__.py
│   ├── config.py
│   ├── weather_api.py
│   ├── weather_parser.py
│   ├── weather_display.py
│   └── main.py
│
├── data/
│   ├── cache/
│   └── favorites.json
│
├── tests/
│   ├── test_api.py
│   ├── test_parser.py
│   └── test_display.py
│
├── .env.example
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Requirements

* Python 3.10 or newer
* Internet connection
* OpenWeatherMap API Key

---

# Installation

Clone the repository:

```bash
git clone https://github.com/your-username/week6-weather-dashboard.git
```

Move into the project folder:

```bash
cd week6-weather-dashboard
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

# API Key Setup

1. Create a free account at OpenWeatherMap.
2. Generate an API key.
3. Create a file named `.env` in the project root.
4. Copy the contents of `.env.example` into `.env`.
5. Replace:

```text
OPENWEATHER_API_KEY=your_api_key_here
```

with your actual API key.

---

# Running the Program

Run the application:

```bash
python weather_app/main.py
```

or

```bash
python -m weather_app.main
```

depending on your import style.

---

# Running the Tests

Run all tests:

```bash
python -m unittest discover tests
```

Run individual test files:

```bash
python -m unittest tests.test_api
python -m unittest tests.test_parser
python -m unittest tests.test_display
```

---

# Sample Menu

```text
===============================
      WEATHER DASHBOARD
===============================

1. Current Weather
2. 5-Day Forecast
3. Favorite Cities
4. Add Favorite City
5. Clear Cache
6. API Information
7. Refresh Weather
0. Exit
```

---

# Technologies Used

* Python
* OpenWeatherMap API
* Requests
* python-dotenv
* JSON
* Object-Oriented Programming (OOP)
* unittest

---

# Future Improvements

* Weather alerts
* Historical weather
* Location detection
* CSV export
* Weather comparison between cities
* Graphical User Interface (GUI)
* Multiple language support
* Air quality information

---

# License

This project was created for educational purposes and may be modified or extended as needed.
