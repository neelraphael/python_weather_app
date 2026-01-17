# Weather App (Python)


A simple Python application that fetches real-time weather data from OpenWeather API.

## Features
- Fetches current weather by city name
- Displays temperature, humidity, and conditions
- Error handling for invalid city names and missing API key

## Technologies Used
- Python 3.11
- PyQt5
- python-dotenv
- Requests library
- OpenWeather API

## How to Run
1. Clone the repository
2. Create a virtual environment
3. Install dependencies:
   pip install -r requirements.txt
4. Create a `.env` file with your API key:

   WEATHER_API_KEY=your_api_key_here
5. Run the app:

   ```bash
   main.py
