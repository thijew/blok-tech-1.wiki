# API's

## Weather API

To get the weather data for my admin page I had to use the following [weather api](/https://open-meteo.com/). I chose the weather API because it's really important for the owner to know what the weather will be like, because when it rains it is way less busy.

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

The data was actually pretty simple to understand and display in my front-end code. Except for the weathercodes I had to find out what weathercodes their were and which icon to display. I had to write a [JS Sript](https://github.com/thijew/blok-tech-1/blob/main/static/scripts/weather-code.js) to display the weathercodes as icons.

This is what it looks like on the webpage:

![weathercodes](./images/weather-api.png)

