# ☀️ Solar Terminator 

The solar terminator is the boundary line that separates the illuminated, daytime side of Earth from the dark, nighttime side. This boundary is not a straight line, but a curved one due to the spherical shape of the Earth. The terminator moves across the globe as the Earth rotates, and its position changes throughout the year depending on the Earth’s tilt and its orbit around the Sun.

The solar terminator is significant in visualizing and understanding the cycle of day and night. It is also used in geographic and atmospheric studies to study the dynamics of sunlight exposure, temperature gradients, and even phenomena like the twilight zone where the Sun is just below the horizon.

<img width="60%" alt="Scherm­afbeelding 2024-11-28 om 05 19 52" src="https://github.com/user-attachments/assets/76da37fc-3036-45b8-b42f-c13b87fe8bd6">

```js
map = {
  const context = DOM.context2d(width, height);
  const path = d3.geoPath(projection, context);
  context.beginPath(), path(graticule), context.strokeStyle = "#ccc", context.stroke();
  context.beginPath(), path(land), context.fillStyle = "#000", context.fill();
  context.beginPath(), path(night), context.fillStyle = "rgba(0,0,255,0.3)", context.fill();
  context.beginPath(), path(sphere), context.strokeStyle = "#000", context.stroke();
  return context.canvas;
}
```

## 🔧 Integrating it in my project


```js
  function calculateSunPosition(date) {
    const now = new Date(date);
    const day = new Date(+now).setUTCHours(0, 0, 0, 0);
    const t = solar.century(now);
    const longitude = ((day - now) / 864e5) * 360 - 180;
    return [longitude - solar.equationOfTime(t) / 4, solar.declination(t)];
  }
```

This function calculates the sun's position `(longitude and declination)` for a specific date. It normalizes the input date by setting the time to midnight UTC, then computes the number of days since the start of the 21st century to determine the sun’s position. The function calculates the longitude based on the time of day and adjusts it for the Equation of Time. It returns an array containing the adjusted longitude and the sun's declination (its position relative to the celestial equator).


```js
  function antipode(coordinates) {
    const [longitude, latitude] = coordinates;
    const antipodeLongitude = longitude + 180;
    const antipodeLatitude = -latitude;
    return [antipodeLongitude, antipodeLatitude];
  }
```

The `antipode` function calculates the antipodal (opposite) point on Earth’s surface for a given set of geographical coordinates (longitude and latitude). It computes the opposite longitude by adding 180° to the original `longitude`, handling the wraparound at `±180°`. The latitude is simply negated to find the opposite point. The function returns the antipodal coordinates, which represent the exact opposite location on Earth.



```js
  function createNightCircle(sun) {
    const radius = 90;
    const center = antipode(sun);
    return geoCircle().radius(radius).center(center)();
  }
```

 This function generates a circular region on Earth that represents the night zone, based on the sun's position. It first calculates the antipodal point (opposite of the sun’s position) using the antipode function. Using D3's geoCircle function, it creates a circle with a fixed radius of 90, centered on the antipodal coordinates. This circle represents the area that is in darkness (nighttime) when the sun is illuminating the opposite side of the Earth.


The `updateSunAndNight` function updates the map visualization to reflect the current sun and night zones. It first calculates the sun’s position using the selected date and time, then creates the night zone circle by calling `createNightCircle()`. It checks if a `.night-zone` path element already exists in the SVG. If not, it appends a new path and sets its properties to represent the night zone. If the path already exists, it updates the path with new data, ensuring the night zone is accurately visualized on the map.

<img width="60%" src="https://github.com/user-attachments/assets/f1852052-91a1-47ea-87fd-a118171516b4" alt="Sunset Visualizer"/>





