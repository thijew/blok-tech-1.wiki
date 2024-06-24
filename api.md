# API's

## Weather API

To get the weather data for my admin page I used the following [weather api](/https://open-meteo.com/). I chose this weather API because it is a free API, no api key is needed to use this weather API, compared to the other weather API's who mostly use an API key. An API key is used to identify the identity of the person making the request this is used for gathering information and extra security. 

The user sends a request to the API server, the API will gather information from a database or other services, the data will then get send to the client case, in my case in JSON format.

This is what the json data will look like:

``` JSON
{latitude: 52.56, longitude: 4.6199994, generationtime_ms: 0.7799863815307617, utc_offset_seconds: 7200, timezone: 'Europe/Berlin', …}
current_weather: {temperature: 17.2, windspeed: 20.4, winddirection: 334, weathercode: 3, is_day: 1, …}
daily: rain_sum: (7) [0.4, 0, 4.8, 0, 0, 0, 0.9]
temperature_2m_max: (7) [18.8, 19.5, 18.8, 18.2, 17.6, 19.7, 20.2]
temperature_2m_min: (7) [15.6, 15.1, 16.8, 16.7, 16, 15.7, 15.5]
time: (7) ['2023-06-29', '2023-06-30', '2023-07-01', '2023-07-02', '2023-07-03', '2023-07-04', '2023-07-05']
[[Prototype]]: Object
daily_units: 
rain_sum: "mm"
temperature_2m_max: "°C"
temperature_2m_min: "°C"
time: "iso8601"
```
To get the API data I use the following code; 

```js
    // Get the weather API
    const url = "https://api.open-meteo.com/v1/forecast?latitude=52.56&longitude=4.61&daily=weathercode,temperature_2m_max,temperature_2m_min,rain_sum&timezone=Europe%2FBerlin"
    let response = await fetch(url);
    let weather = await response.json();

    res.render('pages/admin', { weather, reservations, totalChickenReservations })
```

We fetch data from the API by specifing the URL where we want to get the data from. The URL contains a couple of paramaters so the API knows what data to send. Then we fetch the data by sending a GET request to the url. The data is then stored in the response variable we then parse the json data into the "weather" variable. We can now use the data in our website.

I had some trouble displaying the weather icons, I had to figure out what each weathercode meant and match them with an icon. 
For that I wrote a [JS Script](https://github.com/thijew/blok-tech-1/blob/main/static/scripts/weather-code.js)

This is what it looks like on the webpage:

![weathercodes](./images/weather-api.png)

### Comparison of Weather APIs

1. **Open-Meteo**
- **Pros:**
  - No API key required.
  - Free access with no rate limits.
  - Provides detailed daily weather forecasts.
- **Cons:**
  - Limited historical data.

    2. **OpenWeatherMap**
- **Pros:**
  - Very detailed weather information, including current, historical, and forecast weather.
  - Wide range of services.
- **Cons:**
  - Requires API key.

    3. **WeatherAPI**
- **Pros:**
  - Global coverage.
  - Supports multiple languages.
- **Cons:**
  - Requires API key.


    4. **Weatherbit**
- **Pros:**
  - Detailed data including historical weather.
  - Easy to use.
- **Cons:**
  - Requires API key.

### Why Choose Open-Meteo?

- **Ease of Use:** No need for API keys.
- **Cost:** Free access with no restrictions on usage.
- **Functionality:** Provides all necessary weather information.

### References

- [OpenWeatherMap](https://openweathermap.org/)
- [WeatherAPI](https://www.weatherapi.com/)
- [Weatherbit](https://www.weatherbit.io/)
- [Visual Crossing](https://www.visualcrossing.com/)
- [Open-Meteo](https://open-meteo.com/)