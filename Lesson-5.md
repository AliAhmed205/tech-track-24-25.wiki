#### 22/10/2024

## The Rythm of The Sun

In my project, I tell the story of the sun as a timekeeper for different places on Earth. I demonstrate how the sun shines over the planet and how the times of sunrise and sunset are influenced for each location around the world. Additionally, I reveal patterns and surprising details: in some areas, days are longer or shorter depending on the season, and the variation between different cities is remarkable.


## Sunrise Sunset Api

The dataset from the Sunrise Sunset API provides detailed information about sunrise and sunset times for every location on Earth. In this project, this data is used to give users a real-time visualization of how day and night spread across the globe.

Each day has a unique pattern of sunlight that depends on the time of year, geographic location, and other factors such as latitude. The project helps to make this data meaningful by showing users how cities in different time zones experience the same movement of the sun in different ways.

### JSON Sample
```JSON
{
"results": {
"date": "2024-10-22",
"sunrise": "7:26:14 AM",
"sunset": "6:21:09 PM",
"first_light": "5:57:07 AM",
"last_light": "7:50:16 PM",
"dawn": "6:59:06 AM",
"dusk": "6:48:17 PM",
"solar_noon": "12:53:42 PM",
"golden_hour": "5:44:28 PM",
"day_length": "10:54:55",
"timezone": "America/New_York",
"utc_offset": -240
},
"status": "OK"
}
```
## Interaction with the data 

### Map Interaction
Users can move over a world map and click on locations to retrieve specific sunrise and sunset times. For example, if you click on the Netherlands, you can see exactly when the sun rises and sets for that particular day.

### Search Function
Users can enter a specific city or location and immediately view the times for that place. This works in combination with a toggle, allowing users to track changes in sunrise and sunset times throughout the seasons.

### Terminator Shadow
The main visual element is the solar terminator (the division between day and night) that moves across the globe. Users can scroll through time and follow the movement of the terminator over the Earth. As they track the terminator, the sunrise and sunset times dynamically change for the selected location.

### Time Slider
There is a time slider that allows users to scroll through a day and see how the sun changes over time, from sunrise to sunset.

### Seasonal Patterns 
You can create a toggle for users to view solar patterns over an entire year and discover how these vary by season.

