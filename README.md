# 🌤️ Skyvault — Weather App

A clean, real-time weather app built with **vanilla HTML, CSS, and JavaScript** using the [OpenWeatherMap API](https://openweathermap.org/api).

---

## 📸 Features

- 🔍 Search weather by **city name**
- 🌡️ Toggle between **°C / metric** and **°F / imperial** units
- 📊 Displays: Temperature, Feels Like, Humidity, Wind Speed, Pressure, Visibility
- 🌦️ Dynamic **weather emoji** based on conditions
- ⚠️ Graceful **error handling** for invalid cities or network issues
- 💅 Animated, dark-themed UI — no frameworks needed

---

## 🚀 Getting Started

### 1. Clone or Download

```bash
git clone https://github.com/your-username/skyvault-weather-app.git
cd skyvault-weather-app
```

Or simply download `index.html` as a single file.

---

### 2. Get a Free API Key

1. Go to [https://openweathermap.org](https://openweathermap.org)
2. Sign up for a **free account**
3. Navigate to **API Keys** in your dashboard
4. Copy your API key

> ⏳ New keys may take **10–15 minutes** to activate.

---

### 3. Add Your API Key

Open `index.html` and find this line near the bottom:

```js
const API_KEY = 'YOUR_API_KEY_HERE';
```

Replace `YOUR_API_KEY_HERE` with your actual key:

```js
const API_KEY = 'abc123youractualkey456';
```

---

### 4. Run the App

Just open `index.html` in your browser — no build step, no server needed!

```bash
# Optional: use a local dev server
npx serve .
# or
python -m http.server 8080
```

---

## 📁 Project Structure

```
skyvault-weather-app/
│
├── index.html      # All-in-one: HTML + CSS + JS
└── README.md       # You are here
```

---

## 🛠️ Tech Stack

| Layer      | Technology                        |
|------------|-----------------------------------|
| Markup     | HTML5                             |
| Styling    | CSS3 (custom properties, grid)    |
| Logic      | Vanilla JavaScript (ES6+)         |
| Data       | OpenWeatherMap REST API           |
| Fonts      | Google Fonts (Syne + DM Mono)     |

---

## 🌐 API Details

- **Endpoint**: `https://api.openweathermap.org/data/2.5/weather`
- **Docs**: [Current Weather API](https://openweathermap.org/current)
- **Free tier**: 60 calls/min, 1,000,000 calls/month

### Example Request

```
GET https://api.openweathermap.org/data/2.5/weather
  ?q=London
  &units=metric
  &appid=YOUR_API_KEY
```

### Example Response (simplified)

```json
{
  "name": "London",
  "sys": { "country": "GB" },
  "main": {
    "temp": 14.2,
    "feels_like": 13.1,
    "humidity": 72,
    "pressure": 1012
  },
  "weather": [{ "id": 801, "description": "few clouds" }],
  "wind": { "speed": 4.5 },
  "visibility": 10000
}
```

---

## 💡 Possible Improvements

- [ ] Add a **5-day forecast** (use `/forecast` endpoint)
- [ ] **Geolocation** support (auto-detect user's city)
- [ ] Save **recent searches** in localStorage
- [ ] Add **hourly chart** using Chart.js
- [ ] Light/Dark mode toggle
- [ ] Deploy to **Vercel** or **Netlify** for public URL

---

## 🔒 Security Note

> Never commit your API key to a public repository!

For production, move the key to a `.env` file and use a backend proxy or serverless function to make API calls.

---

## 📄 License

MIT — free to use and modify.

---

## 🙌 Credits

- Weather data: [OpenWeatherMap](https://openweathermap.org)
- Fonts: [Google Fonts](https://fonts.google.com)
- Built with ❤️ using zero dependencies